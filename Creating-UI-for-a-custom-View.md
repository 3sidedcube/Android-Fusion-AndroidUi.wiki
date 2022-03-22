## Preamble
The Fusion library provides a number of Views that we believe will be useful for building modern mobile UI.
However, you may at some point need Fusion to display a View that we haven't provided for in the base library.

The demo app demonstrates the implementation of a custom Card view and model, and this page will use snippets from the example to lead you through the process.

### 1. Create the custom Model class for your View
Follow the steps at the Core Wiki page for [Creating a custom View](https://github.com/3sidedcube/Android-Fusion-Core/wiki/Creating-a-custom-View)

### 2. Create a layout file for your view
As you would on any Android project, you will need to create a layout XML file for the UI element.
The layout for the example Card view may be found [here](https://github.com/3sidedcube/Android-Fusion-AndroidUi/blob/main/demoapp/src/main/res/layout/card_view.xml).

### 3. Implement a ViewHolder for your view
The ViewHolder is responsible for modifying the UI View and/or populating it with data such that it reflects the information stored in the Model.
In order to do this, the ViewHolder class must inherit from `com.cube.fusion.android.core.holder.FusionViewHolder`, as seen in the [example `CardViewHolder`](https://github.com/3sidedcube/Android-Fusion-AndroidUi/blob/main/demoapp/src/main/java/com/cube/fusion/android/demoapp/holder/CardViewHolder.kt):

```kotlin
import com.cube.fusion.android.core.holder.FusionViewHolder
/* ... */
class CardViewHolder(private val binding: CardViewBinding) : FusionViewHolder<Card>(binding.root) {
    /* ... */
    override fun populateView(model: Card) {
	//Custom properties
	binding.title.isVisible = model.title != null
	binding.title.text = model.title ?: ""

	binding.subtitle.isVisible = model.subtitle != null
	binding.subtitle.text = model.subtitle ?: ""

	binding.image.isVisible = model.image?.url != null
	model.image?.url?.let {
		Picasso.get().load(it).placeholder(R.mipmap.ic_placeholder).error(R.mipmap.ic_placeholder).into(binding.image)
	}

	//Padding
	binding.cardViewLinearLayout.setPadding(model.padding)

	//Base properties
	populateBaseView(
		binding.root,
		model,
		android.R.color.transparent,
		R.dimen.card_view_default_corner_radius
	)
    }
    /* ... */
}
```
Firstly, as seen above, the class must pass the root view of your UI element layout to the ViewHolder constructor.
We recommend using ViewBindings (as above) to improve the ease and safety of view access / modification.

Secondly, the class must override the `populateView` method.
This method is where you provide the logic to take information from your particular View class (passed as the model parameter) and update the UI to reflect this data.

The actual body of this method will usually consist of three parts:
1. UI logic for your custom properties. Here, you will set up how the properties you defined in your custom Model class affect the UI.
2. Setting the padding on your view.
3. Calling `populateBaseView()` to set up the UI with all non-padding base `Model` properties.

Some things to note:
* The example `CardViewHolder` does not do anything with the model’s `type` property. You may find occasions where you need this behaviour - for instance, if the iOS side requires extra information that the Android side doesn’t. If not, it may be a sign that either your data source is providing unneeded information, your model has unneeded properties, or you need to add logic that updates the UI to reflect this information.
* Be wary of _conditional_ updating of UI state in your `populateView()` method. These views are placed in a RecyclerView, and so a line such as `model.title?.let{ binding.title.text = it }` could lead to recycled views with `model.title = null` inheriting the text from the previously populated model.

### 4. Implement a ViewHolderFactory for your view
The role of the ViewHolderFactory is to create instances of your custom `FusionViewHolder` class whenever the UI requires it.
As you might expect by now, your ViewHolderFactory must inherit from `com.cube.fusion.android.core.holder.factory.ViewHolderFactory`, as seen in the [example `CardViewHolder`](https://github.com/3sidedcube/Android-Fusion-AndroidUi/blob/main/demoapp/src/main/java/com/cube/fusion/android/demoapp/holder/CardViewHolder.kt):

```kotlin
import com.cube.fusion.android.core.holder.factory.FusionViewHolderFactory
/* ... */
class CardViewHolder(private val binding: CardViewBinding) : FusionViewHolder<Card>(binding.root) {
    class Factory : FusionViewHolderFactory {
	override fun createViewHolder(parent: ViewGroup): CardViewHolder {
	    val binding = CardViewBinding.inflate(LayoutInflater.from(parent.context), parent, false)
	    return CardViewHolder(binding)
	}
    }
    /* ... */
}
```
The ViewHolderFactory simply needs to implement the `createViewHolder()` method, in which the custom view is inflated in the parent `ViewGroup` (again, using ViewBinding makes this process simple) and an instance of the custom ViewHolder for this inflated view is returned.

If you are choosing not to use ViewBinding, your `createViewHolder()` method will have to manually inflate the relevant layout, and pass the necessary reference view(s) via the `FusionViewHolder` constructor.

Typically, as it only requires a couple of lines of code, we tend to include the ViewHolderFactory as a class within the custom ViewHolder, as seen in the example Card ViewHolderFactory.

### 5. Register a ViewResolver for your view

When setting up the `AndroidFusionConfig` for your app, you will need to register a `ViewResolver` to the config's `resolvers` for this custom view.

This resolver should return the custom Model class in `resolveView()`, and the custom ViewHolderFactory in `resolveViewHolder()`.

Most of the time, using the `DefaultViewResolver` implementation should suffice.

The key to register for the `ViewResolver` should be the expected class name from the JSON data.

Take as an example, the registering of the custom `Card` view in the [example app](https://github.com/3sidedcube/Android-Fusion-AndroidUi/blob/main/demoapp/src/main/java/com/cube/fusion/android/demoapp/activity/ContentActivityImpl.kt):
```kotlin
override val fusionConfig: AndroidFusionConfig = run {
		val resolvers = ViewHelper.getDefaultViewResolvers().apply {
			put("Card", DefaultViewResolver(Card::class.java, CardViewHolder.Factory::class.java))
		}
		AndroidFusionConfig(
			/* ... */
			resolvers = resolvers
		)
	}
```

Here, the default set of `ViewResolver`s is constructed, and then the custom view is additionally registered.

Note that, when constructing some of the other elements of the `AndroidFusionConfig`, it may be necessary to pass either `resolvers` or `resolvers.values`.

You should ensure all custom views are registered _before_ passing the map of resolvers (or any properties calculated from it) to any other methods or object constructors, otherwise your custom view may not work as intended.
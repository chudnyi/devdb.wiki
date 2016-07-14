### Optimizing App Performance with Xamarin.Forms – Jason Smith

- [Optimizing App Performance with Xamarin.Forms – Jason Smith - YouTube](https://www.youtube.com/watch?v=RZvdql3Ev0E)

- Enable XamlC
- Dont't bind things that can easily be set statically 
- Leave default value alone
- Be aware of what layout you are using
	- StackLayout with single child is wasteful, same for
	- Grid/anything but ContentView or Frame
- Tranparency is expensive
- Use async/await

### Layout

- Reduce nesting of views
- Try to use LayoutOptions.Fill and LayoutOptions.FillAndExpand (default)
- Make sure as a few of your row/column definitions are Auto sized as posible
- 12 StackLayout do not a Grid make
- RelativeLayout waste CPU
- Use Margins instead of Paddings, it's faster

### Labels
- Measuring text is pretty expensive
- NoWrap faster
- VerticalAligmen bad
- Minimize label text update

### Structure

- Pack Children before Parents
- Не обновлять структуру View в OnAppearing (лучше в конструкторе)

### ListView 

- Stop use TableView (go away in future)
- Do not put ListView in ScrollView, use Header and Footer
- Don't use TableView when you should use ListView
- Don't use TableView unless you can't use ListView
- Use RecycleCells
- Do not change Cell layout based on BindingContext (use DataTemplate selectors)
- Provide an IList<T> as ItemsSource (not IEnumerable)
- ScrollView + StackLayout is not a replacement of ListView

### Navigation Page

- Await Push/PopAsync methods, correctness, app can break
- Do not hide/unhide NavBar frequently

### Carousel Page

- Do not use Carousel Page
- Do use ContentPage containing a CarouselView

### Some properties

- Grid.RowSpacing
- Grid.ColumnSpacing
- StackLayout.Spacing
- Label.Vertical/HorizontalTextAlignment
	- better than Label.VerticalOptions
- View.TranslationX/Y

### Stop callin Layout 

- Calling layout is expensive
- You almost certanly means to set TranslationX/Y anyway 
- If you didn't you mean to subclass Layout<View> - CustomLayout is Easy to make
- Stop calling ForceLayout or InvalidateMeasure

### MessagingCenter

- Pass the messaging center either a static emthod or a instance emthod
- Do not pass a closure/lambda expression (memory leaks)

### Images 

- Image make no effort to downsample (сжимать картинки на сервере)
- Even if it does, it's cheaper to not have to
- Set Image.IsOpaque = true when image is opaque
- Load images from Content instead of Resource

[Image scaling - Wikipedia, the free encyclopedia](https://en.wikipedia.org/wiki/Image_scaling)


### BindableProperty.Create

- Don't use generic version Create
- Use string base version Create with nameof()
- Don't use expression based constraints in RelativeLayout  (do not use RelativeLayout)


## Advanced Things (danger zone)



### Inflate View on background thread (!)
	
- Add to live tree on main thread
- This means it must not become a child of the Application from the background thread
- This will not immediately crash your app, but rather corrupt its state, seriously don't do this
- MessagingCenter will not automatic marshal messages to uithread


### Write your own layout

- Positioning easy to describe but hard to implement with default layouts
- If AbsoluteLayout ALMOST does what you want
- If you need it to just be a fast as humanly posible


**The Basics**

- Override OnSizeRequest
	- Absolutly required in ScrollView
- Override LayoutChildren 
- Call LayoutChildrenIntoBoundingRegion
	- Handle things like Vertical/HorizontalOptions for you, for free!

### Some Questions

- Make layering using Grid
- Cell. ForceUpdateSize 
- Use Gorilla Player for Preview
- 


### MVVM

- [Xama](https://github.com/PrismLibrary/Prism)
- [MvvmCross](https://mvvmcross.com/)
- [MVVM Light Toolkit](http://www.mvvmlight.net/)




### Layout Optimization
- [NuGet Gallery | Xamarin.Forms 1.5.2.6469-pre1](https://www.nuget.org/packages/Xamarin.Forms/1.5.2.6469-pre1)



There is a new experimental layout optimization in this release of Xamarin.Forms. The optimization is complex and currently only impacts layout updates. Effectively the optimization serves to block InvalidateMeasure call chains. To get the best possible performance follow these performance guidelines: 

- Leave the View.VerticalOptions and View.HorizontalOptions alone as much as possible. The default value of Fill or FillAndExpand allows for the best layout optimization. 
- When using a StackLayout, make sure to have only one child set to Expand. 
- Avoid RelativeLayout when possible. 
- When using Grid, avoid Auto rows/columns if possible. Fixed row/cols are best. Stars are equally good if parent tree follows guidelines. 
- When using AbsoluteLayout, avoid using AutoSize if possible. 
- When using Labels, set the LineBreakMode to NoWrap whenever possible. 

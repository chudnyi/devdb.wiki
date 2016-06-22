- [paulpatarinski/Xamarin.Forms.Plugins: Xamarin Forms Plugins](https://github.com/paulpatarinski/Xamarin.Forms.Plugins)
- [Transforming SVG graphics to XAML Metro Icons](http://blogs.u2u.be/diederik/post/2012/07/26/Transforming-SVG-graphics-to-XAML-Metro-Icons.aspx)

## Resources

- [Font Awesome, the iconic font and CSS toolkit](http://fontawesome.io/)
- [encharm/Font-Awesome-SVG-PNG: Font Awesome split to individual SVG and PNG files of different sizes along with Node.JS based generator](https://github.com/encharm/Font-Awesome-SVG-PNG)
- [Noun Project - Icons for Everything](https://thenounproject.com/)

## Libraries

- [praeclarum/NGraphics: NGraphics is a cross platform library for rendering vector graphics on .NET. It provides a unified API for both immediate and retained mode graphics using high quality native renderers.](https://github.com/praeclarum/NGraphics)
- [chrfalch/NControl: Simple Xamarin.Forms wrapper control around the NGraphics library](https://github.com/chrfalch/NControl)
- [chrfalch/NControl.Controls: Control implementations using the NControl library.](https://github.com/chrfalch/NControl.Controls/)


## Links

Доводы в пользу векторной графики в приложении

https://forums.xamarin.com/discussion/comment/106489/#Comment_106489

1 - SPACE : Bitmaps are an incredible waste of space and bandwidth. My app dropped from 130 Mb to only 20 Mb after I have redrawn all graphic assets in SVG.
2 - SPEED : Drawing vector graphics is usually faster and leaner than rendering bitmaps, thanks to the GPUs accelerations now very common on all mobile devices
3 - QUALITY : No matter how much you scale, zoom or rotate an svg asset to fit your UI, it will always preserve perfect quality. Bitmaps instead are quickly degraded if any scaling or manipulation is applied.
4 - SCALABILITY : SVG assets doesn't need to be tailored to the dozen of different devices and screens resolutions. They will automatically render at the best possible quality available at the current display dpi. And they will still be even if the user zoom.
5 - REUSABILITY : SVG assets can be easily reused in many version of the application. You don't need to create different graphics assets for the Mobile, Desktop or Web version of an app, because the vector assets can be easily reused in any platform with no changes.
6 - ANIMATIONS : SVG Assets that need animations for visual feedback (buttons pressed effects, switch sliding, menu expansion when touched, etc.) can be animated indipendently from a specific platform animation API, and the animation is consistent on all platform, while taking advantage of the speed of the system to get the best frame rates, thank to not being limited by a fixed number of precalculated bitmap frames.
7 - OPEN STANDARD : SVG is an open standard for vector graphics, and it is handled natively by graphics applications used by professional artists all over the world, like Inkscape, Adobe Illustrator, Sketch, Corel Draw, etc. on all different platforms. You are not locked in some proprietary format for your user interface elements, allowing a seamless interoperability between staff members and between different projects sharing some assets.

- [5 Days to a Beautiful Xamarin.Forms User Interface – Icons - Syntax is my UI](https://www.syntaxismyui.com/5-days-to-a-beautiful-xamarin-forms-user-interface-icons/)
- [Vector Image View in Xamarin Forms](http://www.thetechnologystudio.co.uk/blog/vector-image-view-in-xamarin-forms/#.V2pC6WiLSUk)

# Introducing iOS8 Day-by-Day

Regular visitors to the ShinobiControls blog may well remember a flurry of
activity in September of last year, coinciding with the release of iOS7. iOS7
Day-by-Day was a daily blog series, which took a look at some of the new features
available to developers in iOS7, with easily-understandable sample projects
demonstrating how to use them. In fact, you can still read last year's series
on the [blog](http://www.shinobicontrols.com/blog/posts/2013/09/19/introducing-ios7-day-by-day)
or in a [free ebook](https://leanpub.com/ios7daybyday).

Nearly a year has passed, and in June at WWDC, Apple unveiled iOS8 to developers.
iOS8 is jam-packed with fantastic new APIs, technologies and frameworks, offering
untold possibilities to developers. With this in mind it gives me great pleasure
to announce that over the coming weeks and months we'll have a new blog series -
the somewhat originally titled "iOS8 Day-by-Day". We'll kick off properly next
week, but check back later this week for an intro to Swift post.

## What is it?

iOS8 Day-by-Day will cover the most significant of the new features available to
developers in iOS8. The posts aren't meant to be back-to-basics tutorials, but
rather a review of the new capabilities and APIs. Every post will have a sample
application or playground which enables the reader to see the new features in
action - something that you can't get from documentation.

## Will it be daily?

Last year, Apple's NDA provided a buffer to write a load of blog posts in advance.
This year, there is no such luxury - we're starting the series before iOS8 is on
general release. iOS8 Day-by-Day will kick-off with a few weeks of daily posts in the
same style of iOS7 Day-by-Day. After this point the frequency is likely to reduce
a little - if this upsets you then please accept my apologies.

## What will it include?

If I gave you the full list, then it would spoil the surprise of finding out
each time a new article is posted. However, I can reveal that the series will
cover topics such as:

- Improvements to unit testing
- New frameworks such as HealthKit
- Adaptive UI
- Building extensions
- Some less-obvious parts of the platform
- more...

## What posts have I missed?

Here's an index of all the posts that have been published so far:

INDEX HERE

This will automatically update as new posts are published.

## How can I ensure that I don't miss a post?

We've set up an email list that you can subscribe to. Every time a new article in
the series is posted we'll send out a short email. Hit the following button to
subscribe:

<div class="createsend-button" style="height:27px;display:inline-block;margin:auto;" data-listid="t/25/0F7/696/E9048CBD08567D6D"></div>

We'll also mention it on twitter: [@shinobicontrols](https://twitter.com/ShinobiControls),
and on [Google+](https://plus.google.com/+ShinobiControls) - you should follow us
to stay informed.

## Will it be written in Swift?

Yes. Although Apple didn't suggest that objC will be going anywhere, Swift is
very much the way forward. Don't let this put you off though. The code I'll be
writing will all be easy to follow - and fairly trivial to translate back in to
objective C, should you wish to. Swift has a lot of incredibly powerful features,
but they won't be the topic of this blog series.

To help you get up to speed, I'll write a short "intro to Swift" blog post as the
first article. This will aim to give you just enough info to follow any sample
code in the following blog posts.

## Where is the source code?

Every single post will have an accompanying project, or playground. This is one
of the fantastic features of iOS8 Day-by-Day - not only do you read about the
new features, but you can actually see them in action.

Each time a new article is posted, the related code will be pushed to the github
repo at [github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day/)


## Can you write an article on x?

Well, maybe. Let me know what it is - I'm [@iwantmyrealname](https://twitter.com/iwantmyrealname)
on twitter. If I don't have plans for it and I reckon it's cool then I'll have
a crack at fitting it in.

The one area I won't write about is games - and that's because I don't know anything
about them. Sorry.

## Should I tell my friends?

Please do! Tweet with the hashtag [#iOS8DayByDay](https://twitter.com/search?q=%23iOS7DayByDay).
The more people that read and comment about the series, the more articles I'm
likely to write :)



Thanks for reading - I hope you enjoy reading the series as much as I enjoy
writing it!


sam

# iOS8 Day-by-Day :: Day 1 :: Swift for Blaggers

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the
[introduction page](http://www.shinobicontrols.com/ios8daybyday),
but have a read through the rest of this post first!

---

## Introduction

![Swift Logo](assets/swift_logo.png)

It won't have gone unnoticed that at WWDC this year, in addition to announcing
iOS8, they also introduced a new programming language in the form of Swift. This
is quite a different language from objective-C in that it is strongly-typed and
includes some features common to more modern languages.

In the interests of embracing anything and everything that's new and shiny, this
blog series will exclusively use Swift. There is a wealth of information out
there about how to learn Swift, and how to interact with the Cocoa libraries -
in fact you can't go wrong with starting out by reading through the official
books:

- [The Swift Programming Language](https://itunes.apple.com/us/book/the-swift-programming-language/id881256329?mt=11&ls=1)
- [Using Swift with Cocoa and Objective-C](https://itunes.apple.com/us/book/using-swift-cocoa-objective/id888894773?mt=11&ls=1)

You should also check out the official
[swift blog](https://developer.apple.com/swift/blog/), and some of the other
[resources](https://developer.apple.com/swift/resources/) made available by
Apple.

Since there is so much good info out there about how to use Swift, this post is
not going to attempt to cover any of that. Instead, it's going to run through
some of the important gotchas and potential pain points when using Swift for
the first time - especially when relating to the system frameworks.

There is an Xcode 6 playground which accompanies this post - including short
samples for each of the sections. You can get hold of it on the ShinobiControls
Github page - at [github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).

If you have any questions or suggestions of other things to add to this post
then do let me know - I'll try to keep it up to date throughout the blog series.
Drop a comment below, or gimme a shout on twitter -
[@iwantmyrealname](https://twitter.com/iwantmyrealname).


## Initialization

Swift formalizes the concepts surround initialization of objects somewhat -
including designated -vs- convenience initializer, and sets a very specific
order of the operations to be called within the initialization phases of an
object. In the coming weeks, there will be an article as part of this series
which will go into detail about how initialization works in Swift, and how this
affects any objective-C that you write - so look out for this.

There is one other fairly major difference in initialization between Swift and
objective-C, and that is return values and initialization failure. In objective-C
an initializer looks a lot like this:

    - (instancetype)init {
      self = [super init];
      if (self) {
        // Do some stuff
      }
      return self;
    }

Whereas in Swift:

    init {
      variableA = 10
      ...
      super.init()
    }

Notice that in objective-C the initializer is responsible for 'creating' and then
returning `self`, but there is no `return` statement in the Swift equivalent.
This means that there is actually no way in which you can return a `nil` object,
which is a pattern commonly used to indicate an initialization failure in objC.

> __NOTE:__ This has indeed changed, and Swift 1.1 introduced failable
> initializers. Refer to the Swift book for more information.

This is apparently likely to change in an upcoming release of the language, but
for now the only workaround is to use class methods which return optional types:

    class MyClass {
      class func myFactoryMethod() -> MyClass? {
        ...
      }
    }

Interestingly, factory methods on objective-C APIs are converted into initializers
in Swift, so this approach is not preferred. However, until language support
arrives, it's the only option for initializers which have the potential to fail.

## Mutability

The concept of (im)mutability is not new to Cocoa developers - we've been used
to using `NSArray` and its mutable counterpart `NSMutableArray` where appropriate,
and even understand that we should always prefer the immutable version wherever
possible. Swift takes this concept to the next level, and bakes immutability into
the language as a fundamental concept.

The `let` keyword defines an immutable variable, which means that you can't change
what it represents. For example:

    let a = MyClass()
    a = MySecondClass() // Not allowed

This means that you can't redefine something specified with the `let` keyword.
Depending on the type of the object referred to, it might itself be immutable
too. If it is a value type (such as a struct) then it will also be immutable.
If it is a reference type, such as a class then it will be mutable.

To see this in action, consider the following `struct`:

    struct MyStruct {
      let t: Int
      var u: String
    }

If you define a variable `struct1` with the `var` keyword then you get the
following behavior:

    var struct1 = MyStruct(t: 15, u: "Hello")
    struct1.t = 13 // Error: t is an immutable property
    struct1.u = "GoodBye"
    struct1 = MyStruct(t: 10, u: "You")

You can mutate the `u` property, since this is defined with `var`, and you can
redefine the `struct1` variable itself, again because this is defined with `var`.
You can't mutate the `t` property, since this is defined with `let`. Now take
a look what happens when you define an instance of a `struct` using `let`:

    let struct2 = MyStruct(t: 12, u: "World")
    struct2.u = "Planet" // Error: struct2 is immutable
    struct2 = MyStruct(t: 10, u: "Defeat") // Error: struct2 is an immutable ref

Here, not only are you unable to mutate the `struct2` reference itself, but you
are also unable to mutate the struct itself (i.e. the `u` property). This is
because a struct is a __value type__.

The behavior is subtly different with a class:

    class MyClass {
      let t: Int
      var u: String

      init(t: Int, u: String) {
        self.t = t
        self.u = u
      }
    }

Defining a variable using `var` gives behavior you might be used to from
objective-C:

    var class1 = MyClass(t: 15, u: "Hello")
    class1.t = 13 // Error: t is an immutable property
    class1.u = "GoodBye"
    class1 = MyClass(t: 10, u: "You")

You can mutate both the reference itself, and any properties defined using
`var`, but you are unable to mutate any properties defined with `let`. Compare
this to the behavior when the instance is defined with `let`:

    let class2 = MyClass(t: 12, u: "World")
    class2.u = "Planet" // No error
    class2 = MyClass(t: 11, u: "Geoid") Error: class2 is an immutable reference

Here you are unable to mutate the reference itself, but you __can__ still mutate
any properties defined with `var` within the class. This is because a class is
a __reference type__.

This behavior is fairly easy to understand, and is well-explained in the
language reference books. There is potential for confusion when looking at
Swift collection types though.

An `NSArray` is a reference type. That is to say that when you create an instance
of `NSArray`, you create an object and your variable is a pointer to the location
of the array itself in memory - hence the asterisk in the objective-C definition.
If you take a look back over what you've learnt about the semantics of reference
and value types with respect to `let` and `var` then you can probably work out
how they would behave. In fact, if you want a mutable version of an `NSArray` you
have to use a different class - in the shape of `NSMutableArray`.

Swift arrays aren't like this - they are value types instead of reference types.
This means that they behave like a struct, not a class. Therefore, the `let` or
`var` keyword not only specifies whether or not the variable can be redefined,
but also whether or not the created array is mutable.

An array defined with `var` can both be reassigned, and mutated:

    var array1 = [1,2,3,4]
    array1.append(5)        // [1,2,3,4,5]
    array1[0] = 27          // [27,2,3,4,5]
    array1 = [3,2]          // [3,2]

But an array defined with `let` can be neither:

    let array2 = [4,3,2,1]
    array2.append(0) // Error: array2 is immutable
    array2[2] = 36   // Error: array2 is immutable
    array2 = [5,6]   // Error: cannot reassign an immutable reference

This is an area with a huge potential for confusion. Not only does it completely
change the way we think about mutability for collections, but it also mixes up
two previously distinct concepts. There is potential that this might be changed
in a future release of the language - so keep an eye on the language definition.

A corollary of this is that since arrays are value types, they are passed by
copy. `NSArray` instances are always passed by reference - so a method which
takes an `NSArray` pointer will point to exactly the same chunk of memory. If
you pass a Swift array into a method, it will receive a copy of that array.
Depending on the type of the objects stored in that array this could either be
a deep, or a shallow copy. Be aware of this whilst writing your code!


## Strong Typing and `AnyObject`

Strong typing is seen as a great feature of Swift - it can allow for safer code,
since what in objective-C would have been runtime exceptions can now be caught
at compile time.

This is great, but as you're working with the objective-C system frameworks
you'll notice a lot of this `AnyObject` type. This is the Swift equivalent of
objective-C's `id`. In many respects, `AnyObject` feels rather un-Swift-like. It
allows you to call __any__ methods it can find on it, but these will result in
a run-time exception. In fact, it behaves _almost_ exactly the same as `id` in
objective-C. The difference is that properties and methods which take no
arguments will return `nil` if that method/property doesn't exist on the
`AnyObject`:

    let myString: AnyObject = "hello"
    myString.cornerRadius // Returns nil

In order to work in a more Swift-like way with the Cocoa APIs, you'll see the
following pattern a lot:

    func someFunc(parameter: AnyObject!) -> AnyObject! {
      if let castedParameter = parameter as? NSString {
        // Now I know I have a string :)
        ...
      }
    }

If you know that you've definitely been passed a string, you don't necessarily
need to guard around the cast:

    let castedParameter = parameter as! NSString

A top-tip is to realize that casting arrays is really easy too. All arrays that
you'll receive from a Cocoa framework will be of the type `[AnyObject]`, since
`NSArray` doesn't support generics. However, in nearly every case not only are
all the elements of the same type, but they are of a known type. You can cast
an entire array in both the conditional and unconditional ways expressed above,
with the following syntax:

    func someArrayFunc(parameter: [AnyObject]!) {
      let newArray = parameter as! [String]
      // Do something with your strings :)
    }

## Protocol Conformance

Protocols are well-understood in Swift - defined as follows:

    protocol MyProtocol {
      func myProtocolMethod() -> Bool
    }

One of the things you often want to do is test whether an object conforms to a
specified protocol, which you could do as follows:

    if let class1AsMyProtocol = class1 as? MyProtocol {
      // We're in
    }

> __NOTE:__ Swift 1.2 allows checking conformance of Swift-only protocols, so
> the following is no longer accurate.

However, this will have an error, because in order to check conformance of a
protocol that protocol must be an objective-C protocol - and annotated with
`@objc`:

    @objc protocol MyNewProtocol {
      func myProtocolMethod() -> Bool
    }

    if let class1AsMyNewProtocol = class1 as? MyNewProtocol {
      // We're in
    }

This can actually be more effort than you'd expect, since in order that a protocol
be labeled as `@objc`, all of its properties and method return types must also
be understood in the objective-C world. This means that you might end up annotating
loads of classes you thought you only cared about in Swift with `@objc`.

## Enums

Enums in Swift have become super-charged. Not only can an enum now have associated
values (which needn't be of the same type), but also contain functions too.

    enum MyEnum {
      case FirstType
      case IntType (Int)
      case StringType (String)
      case TupleType (Int, String)

      func prettyFormat() -> String {
        switch self {
        case .FirstType:
          return "No params"
        case .IntType(let value), .StringType(let value):
          return "One param: \(value)"
        case .TupleType(let v1, let v2):
          return "Some params: \(v1), \(v2)"
        default:
          return "Nothing to see here"
        }
      }
    }

This is really powerful - use it as follows:

    var enum1 = MyEnum.FirstType
    enum1.prettyFormat() // "No params"
    enum1 = .TupleType(12, "Hello")
    enum1.prettyFormat() // "Some params: 12, Hello"

It'll take a little practice to see where you can get some benefit out of the
power of these, but just as an indication of what you can achieve - the optionals
system within Swift is built out of enumerations.


## Conclusion

Swift is really powerful - and it's going to take us a while to establish best
practice and work out what idioms and patterns we can now use that weren't
possible within the constraints of objective-C. This post has outlined some of
the common areas of confusion when moving from objective-C to Swift, but don't
let this put you off. All of the projects associated with this blog series are
written using Swift, and on the most-part are really simple to understand.

There is a playground which contains some of the samples mentioned in this post -
it's part of the Github repo which accompanies this series. You can get it at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).

If you have any questions or suggestions for additions / updates on this page then
please do get in contact. You can leave a comment below, or tweet me - I'm
[@iwantmyrealname](https://twitter.com/iwantmyrealname).

The series starts properly on Monday - with a look at one of the significant new
APIs within iOS8. Join us then - or use the __subscribe__ button below to get an
email reminder that a new post has been published.


sam

# iOS8 Day-by-Day :: Day 2 :: Sharing Extension

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

A __huge__ new feature in iOS8 is the introduction of support for extensions.
These are areas in which developers can enhance the operating system, including
both 3rd-party apps and Apple-provided apps, with their own features and
functionality. There are 6 extensions applicable to iOS:

- Today screen widgets
- Share extensions
- Actions
- Photo editing
- Storage providers
- Custom keyboards

We'll cover some of these in later editions of iOS8 Day-by-Day, but today's article
is focused on sharing extensions.

Sharing extensions give you, the developer of an app, to show an icon on the
common share-sheet, and then to handle the sharing of the content the user has
requested. This means that you can supplement the list of possibilities present
in the OS (e.g. Twitter, Flickr, Sina Weibo).

A word of warning: this topic is not an easy one. From the mere nature of an
extension it is pretty complex. The article will take you through some of the
most common use cases, but be aware that you can pretty much build your own
visual appearance. Apple has some excellent resources in this area, so it's
worth having a read through them if you get stuck with anything.

The sample app for today's post is called "ShareAlike", and demonstrates building
a sharing extension which allows sharing an image and some text. The code is
available on Github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).


## Creating a share extension

Extensions are compiled binaries which have to be contained within an app - it's
not possible to add an extension to the system without an accompanying app.
Xcode has a template for adding an extension to an existing app - it'll set up
a new module within your project and provide you with the required files to get
started.

The major part of a sharing extension is its visual appearance, and as such
you're provided with a subclass of `SLComposeServiceViewController` and a
storyboard. The default appearance of `SLComposeServiceViewController` gives you
a lot of sensible behavior (including a character count, image display, text
entry, post and cancel buttons) and fits in with the iOS UI. In this example
we're going to stick with this default behavior.

In addition to the standard `UIViewController` methods, `SLComposeServiceViewController`
has some methods and properties associated with the lifecycle of a share-sheet
composition view:

- `presentationAnimationDidFinish()` this provides a great hook to perform any
heavy-lifting tasks. We'll use this to extract the image to share.
- `contentText` a string which represents what the user has typed into the
composer
- `didSelectPost()` called when the __Post__ button is tapped. The point to kick
off the upload task.
- `didSelectCancel()` called when the __Cancel__ button is tapped.
- `isContentValid()` called every time the content in the compose view changes.
- `charactersRemaining` is a number which appears on the compose sheet. When
negative its appearance becomes red

Simply adding an extension to your app's project will allow it to be selected when
a user requests to share something. We'll take a look at implementing some useful
functionality soon, but first, let's learn a little about how to build, run
and debug.

### Building, running and debugging

In theory, you should be able to select the scheme associated with the extension
and hit run. You'll then be asked which host app you'd like to debug it in, and
you'll be away. This experience can be more than a little flakey. The only apps
it is possible to choose (as of Xcode 6b3) are your own development apps - not
system apps. This seems a little strange - the perfect app for testing sharing
would be the photos app.

However, the following approach seems to be reliable:

1. Either use your extension's host app, or add a new app to the same project
which has easily available content for sharing. In the sample project, the
__ShareAlike__ host app has an image and a share button which will trigger a
standard UI share sheet:
        @IBAction func handleShareSampleTapped(sender: AnyObject) {
          shareContent(text: "Highland Cow", image: sharingContentImageView.image)
        }

        // Utility methods
        func shareContent(#text: String?, image: UIImage?) {
          var itemsToShare = [AnyObject]()

          if let text = text {
            itemsToShare.append(text)
          }
          if let image = image {
            itemsToShare.append(image)
          }

          let activityViewController = UIActivityViewController(activityItems: itemsToShare, applicationActivities: nil)
          presentViewController(activityViewController, animated: true, completion: nil)
        }
![ShareAlike](assets/sharealike.png)
2. Develop your extension
3. To debug and or test, run the scheme associated with your app. Then when you
hit share then the debugger will automatically attach to the process associated
with the extension.
4. You can use the sharing extension from other apps on the simulator, but you
won't have debugging access. It's good to get it to a working state and then test
it within the Photos app.


### Specifying what can be shared

In the same way that the settings associated with an app are contained within
an __Info.plist__ file, there is an equivalent file for the extension module.
One of the things you can control is the name of the extension which appears
under the icon in the share sheet.

The name is defined by the __Bundle display name__ (`CFBundleDisplayName`):

![Bundle Display Name](assets/bundle_display_name.png)

You can also use the __Info.plist__ file to define under which circumstances
your share extension is applicable - e.g. can it handle videos? There is a very
powerful string-predicate language you can use here, but for 99% of cases, using
a dictionary will suffice.

Inside the `NSExtension` dictionary, there is a `NSExtensionAttributes` dictionary,
one of the values of which is `NSExtenionActivationRule`. This can be a boolean,
a string or a dictionary. The following shows a dictionary with settings which
will enable a single image to be shared, disables videos, files and URLs

![Activation Rules](assets/activation_rules.png)

The different dictionary keys are pretty self-explanatory, and the result can be
seen here; selecting one image to share shows __ShareAlike__ as an option, whereas
two images does not:

![Share Single Image](assets/sharing_1_photo.png)
![Share Two Images](assets/sharing_2_photos.png)

## Validating user input

Now that you've got an understanding of how to create extensions and control them,
let's take a look at implementing some custom behavior. First up is how you can
validate input provided by the user. One of the most common things you might want
to do is to limit the number of characters in text string that the user enters,
and `SLComposeServiceViewController` has create support for this.

As was mentioned in the in the overview of sharing extensions, there is a method
called `isContentValid() -> Bool` which will get called every time that the content of
the text field changes . Returning `true` states that you're happy with the
current content, and therefore the __Post__ button should be enabled. The button
will be disabled if you return `false`. The following implementation will
perform a simple character limit:

    let sc_maxCharactersAllowed = 25

    override func isContentValid() -> Bool {
      if let currentMessage = contentText {
        let currentMessageLength = count(currentMessage)
        charactersRemaining = sc_maxCharactersAllowed - currentMessageLength

        if Int(charactersRemaining) < 0 {
          return false
        }
      }
      return true
    }

The `contentText` property is a `String` which contains the current content of
the compose view. Here you're finding it's length using `count()` (note
that you can't ask a `String` for its length. This approach is always `O(N)`).
`charactersRemaining` is a numeric property, which is represented on the UI.
You then determine whether you have reached the limit or not, and enable/disable
the __Post__ button appropriately.

![Acceptable number of characters](assets/validation_accept.png)
![Too many characters](assets/validation_reject.png)


## Uploading from within an extension

So far you've learnt about how to create an extension, how to configure it and
how to control some of the user experience, but the main purpose of a share
extension is to upload the content to some kind of network end-point. Let's take
a look at that.

Extensions are meant to be much more lightweight than full-blown apps, so you
need to keep resource usage down. You can think of an extension as being invited
by the host app to perform some simple operation - it would be rude to suddenly
attempt to steal the limited system resources from your host. Therefore all
uploading needs to happen as a background process (helpfully introduced in
`NSURLSession` in iOS7). You're probably thinking that this'll be easy - you can
just refer to the relevant chapter in [iOS7 Day-by-Day](https://leanpub.com/ios7daybyday)
and you'll be done. Well, that's not quite true.

There are a couple of complications with this. First of all, it's not trivial to
extract the content (i.e. image) you've been asked to share, and secondly, an
extension doesn't get provided any writable disc access. This might seem a little
strange - why would an extension _need_ disc access? Well, it's all to do with
the background network process - at the point it is called, it will cache the
data on disc and then start the upload in the background. In order that this
can happen, you need to create a shared container within your host app, and
allow the extension to use it for caching. We'll take a look at how to do this
in a minute, but first, let's take a look at how to get hold of the image.

### Extracting an image to upload

There is a property on `SLComposeServiceViewController` called `extensionContext`,
and this contains all the data that's associated with this instance of the
extension, including an array of `NSInputItem` objects, called `inputItems`. An
`NSInputItem` has a collection of `attachments`, each of type `NSItemProvider`.
Each of these attachments represents an item of media - such as an image, a
video, a file or a link.

    func imageFromExtensionItem(extensionItem: NSExtensionItem, callback: (image: UIImage?)->Void) {
      for attachment in extensionItem.attachments as! [NSItemProvider] {
        ...
      }
    }

This is a function which is going to extract a `UIImage` from an extension item.
Notice that this function does not have a return type, but instead returns the
result via a callback closure.

In order to determine whether an attachment contains a media of a particular
type, you need to use the `hasItemConformingToTypeIdentifier()` method.

    if(attachment.hasItemConformingToTypeIdentifier(kUTTypeImage as String)) {
      ...
    }

The type identifier is a string and is part of the framework. In order to get it
imported, you'll need to import the __MobileCoreServices__ module at the top of
your Swift file:

    import MobileCoreServices

There are many type identifiers defined, from incredibly general, to very specific,
including the following:

- `kUTTypeImage`
- `kUTTypeMovie`
- `kUTTypeAudio`
- `kUTTypeSpreadsheet`
- etc

Now that you're sure you have an attachment which includes an image, you need to
extract it. Since this could be an expensive process, it should be performed on
a background queue to ensure that the UI doesn't hang. This uses the
`loadItemForTypeIdentifier()` method, which takes the same type as before, and
a closure to which the result will be delivered:

    // Marshal on to a background thread
    dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0)) {
      attachment.loadItemForTypeIdentifier(kUTTypeImage as String, options: nil) {
          (imageProvider, error) in
          ...
      }
    }

If you're using objective-C then you can use the types of the block parameters
to coerce the result into the type you expect (i.e. into `UIImage`), but this
isn't possible using Swift. Therefore, the `imageProvider` variable will be of
type `NSSecureCoding`. You can then cast this to `NSData`, and create an image
from this:

    var image: UIImage? = nil
    if let error = error {
      println("Item loading error: \(error.localizedDescription)")
    }
    image = imageProvider as? UIImage
    dispatch_async(dispatch_get_main_queue()) {
      callback(image: image)
    }

Notice that at the end of this, there is a `callback()` with the created `image`
object.

This process of extracting the image from the attachments can be kicked off
whilst the user is entering their text - after the view has finished animating
into view. There is a perfect method to for this:

    var attachedImage: UIImage?

    override func presentationAnimationDidFinish() {
      // Only interested in the first item
      let extensionItem = extensionContext?.inputItems[0] as! NSExtensionItem
      // Extract an image (if one exists)
      imageFromExtensionItem(extensionItem) {
        image in
        if image {
          dispatch_async(dispatch_get_main_queue()) {
            self.attachedImage = image
          }
        }
      }
    }

This method asks for the image to be extracted, and in the callback it saves it
off into the instance property `attachedImage`.


### Performing a background upload

Once the user has completed their entry, and clicks the __Post__ button, then
the extension should upload the content to some web service somewhere. For the
purposes of this example, the URL of the endpoint is contained within a property
on the view controller:

    let sc_uploadURL = "http://requestb.in/oha28noh"

This is a URL for the Request Bin service, which gives you a temporary URL to
allow you to test network operations. The above URL (and the one in the sample
code) won't work for you, but if you visit [requestb.in](http://requestb.in/) then
you can get hold of your own URL for testing.

As mentioned previously, it's important that extensions put very little strain
on the limited system resources. Therefore, at the point the __Post__ button
is tapped, there is no time to perform a synchronous, foreground network operation.
Luckily, `NSURLSession` provides a simple API for creating background network
operations, and that's what you'll need here.

The method which gets called when the user taps post is `didSelectPost()`, and
in its simplest form it must look like this:

    override func didSelectPost() {
      // Perform upload
      ...

      // Inform the host that we're done, so it un-blocks its UI.
      extensionContext?.completeRequestReturningItems(nil, completionHandler: nil)
    }

Setting up an `NSURLSession` is pretty standard:

    let configName = "com.shinobicontrols.ShareAlike.BackgroundSessionConfig"
    let sessionConfig = NSURLSessionConfiguration.backgroundSessionConfigurationWithIdentifier(configName)
    // Extensions aren't allowed their own cache disk space. Need to share with application
    sessionConfig.sharedContainerIdentifier = "group.ShareAlike"
    let session = NSURLSession(configuration: sessionConfig)

The important part to note of the above code segment is the line which sets the
`sharedContainerIdentifier` on the session configuration. This specifies the
name of the container that `NSURLSession` can use as a cache (since extensions
don't have their own writable disc access). This container needs to be set up
as part of the host application (i.e. _ShareAlike_ in this demo), and can be done
through Xcode:

1. Go to the capabilities tab of the app's target
2. Enable __App Groups__
3. Create a new app group, entitled something appropriate. It must start with `group.`.
In the demo the group is called `group.ShareAlike`
4. Let Xcode go through the process of creating this group for you.

![App group for host app](assets/app_groups_host_app.png)

Then you need to go to the extension's target, and follow the same process. Note
that you won't need to create a new app group, but instead select the one that
you created for your host application.

![App group for extension](assets/app_groups_extension.png)

These app groups are registered against your developer ID, and the signing process
ensures that only your apps are able to access these shared containers.

Xcode will have created an entitlements file for each of your projects, and this
will contain the name of the shared container it has access to.

Now that you've got your session set up correctly, you need to create a URL
request to perform:

    // Prepare the URL Request
    let request = urlRequestWithImage(attachedImage, text: contentText)

This calls a method which constructs a URL request which uses HTTP POST to send
some JSON, which includes the string content, and some metadata properties about
the image:

    func urlRequestWithImage(image: UIImage?, text: String) -> NSURLRequest? {
      let url = NSURL.URLWithString(sc_uploadURL)
      let request = NSMutableURLRequest(URL: url)
      request.addValue("application/json", forHTTPHeaderField: "Content-Type")
      request.addValue("application/json", forHTTPHeaderField: "Accept")
      request.HTTPMethod = "POST"

      var jsonObject = NSMutableDictionary()
      jsonObject["text"] = text
      if let image = image {
        jsonObject["image_details"] = extractDetailsFromImage(image)
      }

      // Create the JSON payload
      var jsonError: NSError?
      let jsonData = NSJSONSerialization.dataWithJSONObject(jsonObject, options: nil, error: &jsonError)
      if jsonData {
        request.HTTPBody = jsonData
      } else {
        if let error = jsonError {
          println("JSON Error: \(error.localizedDescription)")
        }
      }

      return request
    }

This method doesn't actually create a request which uploads the image, although
it could be adapted to do so. Instead, it extracts some details about the image
using the following method:

    func extractDetailsFromImage(image: UIImage) -> NSDictionary {
      var resultDict = [String : AnyObject]()
      resultDict["height"] = image.size.height
      resultDict["width"] = image.size.width
      resultDict["orientation"] = image.imageOrientation.toRaw()
      resultDict["scale"] = image.scale
      resultDict["description"] = image.description
      return resultDict
    }

Finally, you can ask the session to create a task associated with the request you've
built, and then call `resume()` on it to kick it off in the background:

    // Create the task, and kick it off
    let task = session.dataTaskWithRequest(request!)
    task.resume()

If you run through this process now, with your own requestb.in URL in place, then
you can expect to see results like this:

![Request Bin Success](assets/request_bin_example.png)


## Conclusion

Sharing extensions are just one of the extensions available to developers in iOS8,
and represents Apple opening up the operating system in a way they've been
asked to do for a while. Interestingly, it's done in a way that has prioritized
security and privacy, arguably at a small cost of customizability.

Building sharing extensions is far from trivial, and along the route there are
many things that can trip you up. However, if it's applicable to you and your app
then it's definitely worth investing the time in. The API is good, and the gain
to your users could be huge.

The code for this project is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
In order to get the uploading working, you will need to ensure that you've got
a shared container configured correctly, although the project file should do
most of that for you.

Look out for future articles in the iOS8 Day-by-Day series which will investigate
some of the other new extensions available in iOS8.

Any questions / comments / complaints then drop me a tweet - I'm
[@iwantmyrealname](https://twitter.com/iwantmyrealname).


sam
# iOS8 Day-by-Day :: Day 3 :: UIVisualEffects

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

As part of the iOS7 refresh the concept of visual depth within an app was
introduced. This include some stunning visual effects involving live-filtering
content in the background of the current view. This can be seen all over iOS7 -
from the navigation bar blurring the content as it scrolls underneath it, to the
background of control center.

This type of filter is computationally expensive, and in iOS7, developers weren't
provided with an API to the underlying hardware-accelerate functionality, so we
all built our own versions. Most of these were on the CPU, and therefore often
weren't performant enough to cope with live-views. In iOS8 there's a new option
available in the form of `UIVisualEffects`. Apple has made their underlying
implementation publicly accessible, so now you too can get cool blurring-style
effects in your apps.

The app which accompanies this project displays an image, and has an overlay view
with controls to vary the transform applied to the image. Before using the
UI visual effects it looks like this:

![No Effect](assets/no_effect.png)

The source code for the app is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
Feel free to send any pull requests or issues you find :)


## Blurring with UIVisualEffectView

The architecture associated with the visual effects includes 2 classes:

- `UIVisualEffect` Specifies which kind of visual effect you want to apply. Choices
are currently __blur__ or __vibrancy__.
- `UIVisualEffectView` The view which actually performs the effect. You add your
overlaid content to the `contentView` property and add the visual effect view
itself to your view hierarchy.

In order to construct a `UIVisualEffectView` you need to have created a `UIVisualEffect`.
To create a blur effect, use the `UIBlurEffect` subclass:

    // Create the blur effect
    let blurEffect = UIBlurEffect(style: .Light)

You create a blur effect with a particular style, of which there are 3 choices:

- `ExtraLight` Blurs and results in a lighter hue than the background
- `Light` Similar hue to that of the background
- `Dark` Darker appearance than the background

Since `ExtraLight` and `Dark` involve changing the hue as well as blurring, they
involve an additional render pass, and are therefore marginally more expensive.

Once you've created a visual effect, then you can create a view to enable it
to be rendered on screen:

    let blurEffectView = UIVisualEffectView(effect: blurEffect)

The reason that you've created this blur view is so that you can use it as a
background for some content you wish to display. Importantly, you do __not__
add the content as a subview of the effect view itself, but rather its
`contentView` property:

    blurEffectView.contentView.addSubview(contentView)

Then, you just have to add the `blurEffectView` to your view hierachy and you're
done.

    containerView.addSubview(blurEffectView)

### A real-world example

Well, that's the theory. In practice, you have to size and position your view
appropriately. Which isn't too difficult in itself. But I like to design my view
in a storyboard, using auto layout. When you remove a view from the hierarchy
(as you have to do in this case) it loses any layout constraints associated with
its superview, therefore you need to re-create some. In most cases you want the
content to be the same size as the visual effects view, which in turn should be
the same size as its container.

    // Prepare autolayout
    contentView.setTranslatesAutoresizingMaskIntoConstraints(false)
    blurEffectView.setTranslatesAutoresizingMaskIntoConstraints(false)
    applyEqualSizeConstraints(blurEffectView.contentView, v2: contentView)
    applyEqualSizeConstraints(containerView, v2: blurEffectView)

Where the `applyEqualSizeConstraints is as follows`:

    func applyEqualSizeConstraints(v1: UIView, v2: UIView, includeTop: Bool) {
      v1.addConstraint(NSLayoutConstraint(item: v1, attribute: .Left, relatedBy: .Equal,
                                          toItem: v2, attribute: .Left, multiplier: 1, constant: 0))
      v1.addConstraint(NSLayoutConstraint(item: v1, attribute: .Right, relatedBy: .Equal,
                                          toItem: v2, attribute: .Right, multiplier: 1, constant: 0))
      v1.addConstraint(NSLayoutConstraint(item: v1, attribute: .Bottom, relatedBy: .Equal,
                                          toItem: v2, attribute: .Bottom, multiplier: 1, constant: 0))
      v1.addConstraint(NSLayoutConstraint(item: v1, attribute: .Top, relatedBy: .Equal,
                                          toItem: v2, attribute: .Top, multiplier: 1, constant: 0))
    }

In the accompanying demo app, adding this functionality allows the layout of the
controls to be in a storyboard. It results in an overlaid image controls view
that looks like this:

![Blur Effect](assets/blur_effect.png)


## Improving legibility with vibrancy

When this topic was introduced you may have noticed that in addition to the blur
effect, there is also a __vibrancy__ effect. Vibrancy is used in combination with
a blur effect, and it applies a recoloring effect to the content itself (as opposed
to the blur effect which only affects the background). This effect effect not
only looks great, it also ensures that the content is always legible.

Since the vibrancy needs to appear different for each of the different blur effect
types, it's necessary to initialize it with a blur effect. This means that it's
not possible to apply a vibrancy effect to a view which doesn't also have a blur
effect applied to it.

In exactly the same way you did with the blur effect, create an effect object, and
then create a view which uses this:

    // Create the vibrancy effect - to be added to the blur
    let vibrancyEffect = UIVibrancyEffect(forBlurEffect: blurEffect)
    let vibrancyEffectView = UIVisualEffectView(effect: vibrancyEffect)

You add your content as a subview to the vibrancy effect view, and that in turn
to the blur effect view:

    vibrancyEffectView.contentView.addSubview(contentView)
    blurEffectView.contentView.addSubview(vibrancyEffectView)

Then add the `blurEffectView` to your view hierarchy to display it:

    containerView.addSubview(blurEffectView)

You can use the same autolayout dance as before to ensure that the view sizes
are all correct:


    // Prepare autolayout
    contentView.setTranslatesAutoresizingMaskIntoConstraints(false)
    blurEffectView.setTranslatesAutoresizingMaskIntoConstraints(false)
    vibrancyEffectView.setTranslatesAutoresizingMaskIntoConstraints(false)

    applyEqualSizeConstraints(vibrancyEffectView.contentView, v2: contentView)
    applyEqualSizeConstraints(blurEffectView.contentView, v2: vibrancyEffectView)
    applyEqualSizeConstraints(containerView, v2: blurEffectView)

This will result in this really rather cool effect:

![Blur and Vibrancy](assets/blur_vibrancy_effect.png)


## Performance Concerns

Creating these effects is hard work - involving multiple render passes. Therefore
it's quite possible that on older devices using these with complex backgrounds
can result in framedropping - which appears to users as choppiness. Even if the
device can cope with it, the process will be quite power hungry. Therefore, it's
important to use carefully, and ensure that you are fully aware of what usage
entails.

In addition, Apple makes some recommendations on how to best use the visual effects
view:

- Don't use transparency in the background of the visual effects view.
- Don't use masking in any superviews.
- To snapshot when you're using a visual effects view, you need to capture the
entire window or screen in order for the effect to be visible.


## Conclusion

This is a really powerful feature of iOS8 - and will really allow developers to
easily create apps which sit really well within the depth-model introduced in
iOS7. It was a little disappointing that this ability wasn't available in iOS7,
so it's good to have it ready to go in iOS8.

Go and give it a try, but remember not to go wild with it - keep concerns of
performance and energy usage at the forefront of your mind.

Don't forget that the code which accompanies this blog series is all available
on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
Feel free to send any pull requests or issues you find, or gimme a
shout on twitter -
[@iwantmyrealname](https://twitter.com/iwantmyrealname).

sam
# iOS8 Day-by-Day :: Day 4 :: Custom Fonts in Interface Builder

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

It is not unreasonable to want to use custom fonts in your apps, and it has been
possible to do so for a while on iOS. However, it has always been troublesome
designing the UI in Interface Builder, since you have to build your interface
with the system font. The resulted in building and running your app repeatedly
to get the desired result.

Well, Xcode 6 finally changes this! Now, any custom fonts present in your app's
bundle will be available in Interface Builder, and will render as they would
look in your running. This will be a noticeable jump in productivity, and you'll
learn how easy it is to use in today's day-by-day article.

There isn't really any source _code_ associated with today's post, but there is
a project which demonstrates the functionality. The code is available on github
at [github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).

## Font availability within Interface Builder

Interface Builder is able to pick up any fonts that are part of your app's bundle,
and the easiest way to ensure this is to drag your __ttf__ or __otf__ file from
the finder into the app:

![Font Installation](assets/font-installation-in-ib.png)

Then, you'll be able to select this font using the attributes inspector in Xcode,
when editing a __xib__ or __storyboard__ file:

![Font Selection](assets/font-selection-in-ib.png)

This will then update the appearance of the view appropriately in Interface
Builder:

![Font Appearing in IB](assets/font-appearing-in-ib.png)

This is great, but if you run your app up now, then you'll very quickly realise
that it's not a completely happy story:

![Font not working](assets/font-not-working-portrait.png)

## Declaring fonts for use within your app

The reason that your font isn't being picked up at runtime, is because although
Interface Builder is able to pick up any fonts in the bundle, you still have to
declare them in the plist (as before) in order to use them.

This is as simple as opening up the app's __Info.plist__ file, either directly
from the project navigator, or using the __Info__ tab of the target's settings
page, and adding the font:

![Adding font to PList](assets/font-added-to-plist.png)

You can run your app up again now, and this time you'll see it working!

![Font working](assets/font-working-portrait.png)

## Conclusion

Today's was quite a short post, but it represents a fix in Interface Builder which
has been niggling at developers for a long time. I think that the little bits
and pieces like this that Apple has been working on within the developer toolset
demonstrates their commitment to making the process much more friendly.

As ever, the demo project is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
If you have any questions, comments, or just want to say hi, I'm
[@iwantmyrealname](https://twitter.com/iwantmyrealname) on twitter.

sam
# iOS8 Day-by-Day :: Day 5 :: Auto-sizing table view cells

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

In iOS7 developers were introduced to the concept of dynamic type - which allows
the user to change the font size used within apps, via the settings panel. This
is really powerful, and can drastically improve the user experience for users
with varying qualities of eye-sight.

However, there was a huge problem associated with this - in the form of table
views. Although the type size can change, it was up to the developer to
define the height of cells in the table view. This would mean either
pre-calculating the values, or calculating them on the fly, neither of which was
easy. Surely there must be a better way?

Well, in iOS8 it is finally possible to have table view cells which can autosize
themselves. In this project we'll take a look at how easy it is to implement,
with a demo associated with dynamic type and with custom cells.

As with all articles in this series, the sample project is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).

## Using the 'stock' table view cells

When you first create a table view, chances are you've just used the stock
table view cells - of which there are 4 styles (basic, left detail, right detail,
and subtitle). In iOS8, the labels in the base `UITableViewCell` are pre-configured
for dynamic type. This means that they adapt to the text size specified in the
device settings panel.

Since these cells are also laid out using autolayout, they will autosize to fit
the differing sizes of text.

This actually means that you get auto-sizing table view cells __for free__ if you
just use the stock cells. To see this in action run up the accompanying
__MagicTable__ app:

![Stock Cells Small](assets/stock_small.png)

If you then use the settings to change the text size (in the same way as iOS7):

![Set Small Text Size](assets/set_small_text.png)
![Set Large Text Size](assets/set_large_text.png)

And then return to the __MagicTable__ app then you'll be able to see the effect:

![Stock Cells Large](assets/stock_large.png)

This is all well, and good, but more often than not you'll want to create your
own custom table cells. In order to do this, you need to understand a little bit
more about how the auto sizing actually works - let's take a look at that next.

## Creating custom table view cells

Traditionally setting the row height for a table view cell would be done on the
table - using the `rowHeight` property. In order to vary the row size on a per-row
basis, you would use the table view delegate method `estimatedHeightForRowAtIndexPath:`
to return a different height for each row.

The problem for this approach is that you either need to know the row height at
compile time, or calculate the row height for each row at run-time. The delegate
method is called when the tableview first appears, which means that you need to
calculate the cell height _before_ the cells are created. In order to do this you
can end up writing layout code twice - once for size calculations and once for
display. This process can take a long time to perform - and involves entirely
up-front calculations.

iOS7 introduced `estimatedRowHeight`, which transformed the row-height requests
into lazy calculations - only requesting the height for a row once it is about to
be displayed on the screen. However, it still required you to calculate the row
height yourself.

In iOS8, you can still use these approaches, however, cells can now be responsible
for their own sizing - via autolayout. This is both great from an ease-of-use
perspective and also from a software design angle. A cell is responsible for its
own layout, so it makes sense that it should also be responsible for determining
its own height.

It's actually pretty easy to get auto-cell height working for a custom cell. The
most important part is that your constraints properly define the height of the
cell.

You must provide an estimated height for the rows, and if you provide an actual
height (either via the property on the table, or via the delegate) then this will
override any calculated cell size. In order to specify that you haven't set a cell
height, use the `UITableViewAutomaticDimension` constant:

    tableView.rowHeight = UITableViewAutomaticDimension

The constraints need to relate to the `contentView` within a `UITableViewCell`,
and can be set up in code or in IB. The accompanying project sets up contraints
in IB:

![Creating Constraints](assets/creating_constraints.png)

In order to demo the different heights, the datasource for the table in
__MagicTable__, changes the font height of the custom label depending on the
label:

![Custom Cells](assets/custom_cells.png)


## Conclusion

Auto-sizing table view cells is something that developers have longed for, and
it's great news that iOS8 introduces this functionality. In many cases, since
you should already be using auto-layout, you'll just get this functionality for
free - just a matter of not specifying cell heights. It's definitely worth the
time to go and ensure that your existing tableviews support this behaviour.

As with all articles in this series, the sample project is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
If you have any questions then feel free to comment below or hit me up on
twitter - I'm [@iwantmyrealname](https://twitter.com/iwantmyrealname).

sam
# iOS8 Day-by-Day :: Day 6 :: Profiling Unit Tests

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

Unit tests are widely accepted as incredibly useful tools to aid writing better
software. They allow you to establish the behaviour of your code before putting
it in front of end-users, and to ensure that everything works as expected in
conditions which aren't necessarily default.

In Xcode 5 __OCUnit__ was replaced with __XCUnit__, but there was very little
noticeable difference to end users. In Xcode 6, __XCUnit__ has had a few features
added to it, one of which is the ability to measure the performance of a piece
of code. This is really helpful to find sticking points in your app, and then
iteratively improve the performance.

The app which accompanies this article demonstrates how you can use the
new performance testing features of __XCUnit__ to improve the speed of a simple
algorithm. In this instance it takes a naive implementation of a moving average,
measures the performance, before creating a new implementation which has better
performance.

The code is available on github at [github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day),
so grab it. Any questions then hit me up on twitter [@iwantmyrealname](https://twitter.com/iwantmyrealname).


## Measuring Test Performance

The concept behind the new performance measuring functionality in __XCTest__ is
you can specify a block which the test runner will run repeatedly, measuring the
time it takes to complete each time.

Each time you run your test suite, this performance measurement will be repeated,
and a comparison to the last time will be displayed. This allows you to spot
regressions in performance easily, and to iterate on improving performance.

Implementing this is really simple - `XCTestCase` now has method called
`measureBlock` on it. This takes a `void` block/closure and times it:

    func testSampleTestPerformance() {
      self.measureBlock() {
        // Code under test
        methodCallUnderTest()
      }
    }

This might become a little clearer with a specific example.

## Moving average example

Moving average is a common problem in computing, and is basically an implementation
of a finite impulse response filter with unit weights. There are many ways to
implement it, but the simplest is as follows:

    func calculateMovingAverage(data: Double[]) -> Double[] {
      // Create an array to store the result
      var result = Double[]()

      // Now perform the calculation
      for i in 0...(data.count - windowSize) {
        let slice = data[i..(i+windowSize)]
        let partialSum = slice.reduce(0) { $0 + $1 }
        result.append(Double(partialSum) / Double(windowSize))
      }
      return result
    }

The moving average is the mean of a window which moves along the input array - which
is exactly what is being implemented here. This method is part of the
`NaiveMovingAverageCalculator` class, which we can then put under test.

    class MovingAverageTests: XCTestCase {
      let calculatorCreator : () -> MovingAverageCalculator = { return NaiveMovingAverageCalculator() }
      var calculator: MovingAverageCalculator = NaiveMovingAverageCalculator()

      override func setUp() {
        super.setUp()
        // Reset the calculator
        calculator = calculatorCreator()
      }

      func testMovingAveragePerformance() {
        // This is an example of a performance test case.
        calculator.windowSize = 1000
        self.measureBlock() {
          // Put the code you want to measure the time of here.
          let randomArray = self.RandomDouble(10000)
          let result = self.calculator.calculateMovingAverage(randomArray)
          XCTAssertEqual(result.count, 9000)
        }
      }

      func RandomDouble(length: Int) -> Array<Double> {
        srand48(time(nil))
        var result = Double[]()
        for i in 1..length {
          result.append(drand48())
        }
        return result
      }
    }

There is one test method in the above code sample (`testMovingAveragePerformance()`),
which includes the key `measureBlock()` method. Inside this block we are using
the `RandomDouble()` utility method to create an array of random doubles of length
`10000`, before requesting the calculator to generate the moving average.

When you run this test suite then that test will be run 10 times. Once completed
you can click the tag on the right hand side to see how it performed:

![Initial Result](assets/setting_the_baseline.png)

You can see a column chart of the time for each test run - giving you an indication
of the variance. You can also see the mean time and its standard deviation. Setting
a baseline saves this result, and then subsequent test runs will be compared to
this. In fact, in the above picture, the baseline was set and you can see that
a subsequent test run had only a tiny difference in performance, as you would expect.


## Improving the moving average

Having decided that 6 seconds is an incredibly long time to perform a moving
average, you can go ahead an attempt to improve upon it. The result of this
is the `BetterMovingAverageCalculator` class, which has the following
`calculateMovingAverage()` method:

    func calculateMovingAverage(data: Double[]) -> Double[] {
      var result = Double[]()

      var currentSum = data[0..windowSize].reduce(0) { $0 + $1 }
      result.append(Double(currentSum) / Double(windowSize))
      for i in 0..(data.count - windowSize) {
        // Remove the first entry
        currentSum -= data[i]
        // And add the new one
        currentSum += data[i + windowSize]
        // Save it off
        result.append(Double(currentSum) / Double(windowSize))
      }

      return result
    }

This approach is a common improvement to a moving average - keeping a running
sum means that the same sum operation is not repeated for every output value.

To see how this fairs in comparison to the original implemention, you can just
update the test class as follows:

    let calculatorCreator : () -> MovingAverageCalculator = { return BetterMovingAverageCalculator() }
    var calculator: MovingAverageCalculator = BetterMovingAverageCalculator()

Now running the test suite again will cause the following balloon to appear:

![Small improvement](assets/small_improvement_pic.png)

If you click on it, you can reveal more result data:

![Large improvement](assets/large_improvement_pic.png)

That's quite a huge difference - well over 95%. It'd be great if it was that easy
to optimise all code.

If you're happy with this new code, then you can reset the baseline to the new
calculator, and you'll have changed your benchmark. The results can be checked
in to source control and shared with your team, so you're all working to the same
baselines.


## Conclusion

There is a popular adage in software engineering, that you shouldn't optimise
prematurely, so you probably shouldn't be throwing this new functionality all
over your tests.

However, there are a couple of cases that this new tools really caters for:

- Ensuring that performance regressions are noticed, caught and dealt with or
accepted.
- Making optimisation a lot easier when the time comes.

It can be used in conjuction with a more fine-grained profiler, such as that
provided by instruments to really assist with improving the performance of your
app.

The code for this moving average project is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
Feel free to fork it, and write a more optimal moving average calculator :)
As ever, questions / comments below or via [@iwantmyrealname](https://twitter.com/iwantmyrealname).


sam
# iOS8 Day-by-Day :: Day 7 :: Adaptive Layout and UITraitCollection

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

Adaptive UI is probably the most important concept to be introduced in iOS8. It
might not seem like it at first, but abstracting the UI away from dependencies
on things like device and orientation, allows closer concentration on the design
itself, and less on the mechanics of implementation.

The most significant aspect to adaptive UI in iOS8 is adaptive layout - that is
layout which can automatically change depending on particular characteristics
of the container.

This leads on to having universal storyboards - i.e. a single storyboard which
can be used on multiple devices. This might well make storyboards an even more
attractive proposition.

Today's post will give a quick introduction to adaptive layout in iOS8. The
accompanying project demonstrates a universal storyboard, with varying layouts.
It's available as part of the github repo at
[github.com/shinobicontrols/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).


## Adaptive Layout

iOS8 introduces the concept of __size classes__ - which are used to categorise
the amount of space in a particular dimension. There are 2 possible classes - 
__Regular__ and __Compact__. Every view has particular size classes associated
with them via a __TraitCollection__. By default these are defined by the device,
but they can be overriden. A view can then customise it's view according to its
size classes. The classes and their use on different devices are outlined below:

|                  | Vertical Size Class | Horizontal Size Class |
|------------------|:-------------------:|:---------------------:|
| iPad Portrait    | Regular             | Regular               |
| iPad Landscape   | Regular             | Regular               |
| iPhone Portrait  | Regular             | Compact               |
| iPhone Landscape | Compact             | Compact               |

The key thing to consider here is that when designing layouts, you don't _have_
to specify a size class - i.e. you might create a generic layout, and then override
a few bits of the layout for the compact vertical size class.

Because of these size classes you are able to use just one universal storyboard
for both iPad and iPhone layouts - removing an entire category of errors caused
by mistakes in copying between the two storyboards.

Interface builder in Xcode 6 makes this process really rather easy to follow, with
the new trait override selector. This can be found in the bar at the bottom of the
view and allows you to specify exactly which size class combination your design
is currently for.

![Size class overrides](assets/size_class_selector.png)

The process for creating adaptive layouts should be as follows:

1. Start by creating the generic layout. This should be the base layout - the one
from which the other layouts inherit - they are specializations of this layout -
not completely independent.
2. Implement your layout specializations in the _least_ constricting override
class.

The key to this is thinking less in terms of devices, and more in terms of the
layout itself.

When you specify a size class override in IB then you'll see the bottom bar
turn blue:

![Blue bottom bar](assets/blue_bar.png)

You are then able to add or remove layout constraints, and even (un)install views
to configure a specific layout for this size class.

For example, the following is a screenshot from the accompanying project, in the
'base values' mode:

![Any/Any](assets/any_any.png)

and here for horizontally compact classes:

![Any/Compact](assets/any_compact.png)

You can see that the layout has changed, with the picture moving to the left
rather than being at the bottom. You should also spot that the sizes of the views
on the storyboard don't relate to the devices. This is to encourage you to move
away from thinking of pixel-perfect device appearance, and more towards the concept
of generalized layout.

Removing layout constraints for particular size class overrides is known as
uninstalling them - and can be done by pressing delete whilst the constraint is
selected. The view of constraints in the document navigator shows both the
installed and uninstalled constraints:

![Constraints](assets/constraints.png)

You can view all the constraints which affect a particular view in the size
inspector, with an option to see all constraints, or just those for the current
size class:

![Size Inspectors](assets/constraint_inspector.png)

That's pretty much all you actually need to know in order to get started with
adaptive layout. The key thing to remember is to think in terms of generalized
layout, and not specifics for different devices.


## Xcode Assistance

This approach can seem a little daunting at first, but Xcode 6 has some helpful
features to ease your transition to the new way of thinking. The first is a new
assistant view which will show you what your layout looks like on different
devices, without having to run the project up on a simulator.

You access the preview by opening an assistant editor, and then selecting the
preview from the jump bar:

![Opening the preview editor](assets/opening_preview_assistant_editor.png)

Once there you can add preview for different devices, and rotate them to your
chosen orientation:

![Preview editor](assets/preview_editor.png)

The views in the preview will update as you change the layouts in the storyboard.

The other new addition to your toolkit is resizable simulators - these are simply
simulators for which you can specify both point sizes and size classes. These
are accessible from the list of simulators in the same way as the standard
device simulators:

![Starting Resizeable Simulator](assets/starting_resizable_simulator.png)

You can then see how your design works at a multitude of different resolutions
and size classes. The following show a simulator running at different resolutions,
but with both horizontal and vertical size classes set to 'compact'.

![iPhone Huge](assets/iphone_huge.png)
![iPhone Tiny](assets/iphone_tiny.png)


## Conclusion

The technologies behind adaptive layout aren't actually that complicated. It
involves you rethinking how your design works. If you haven't already embraced
the world of autolayout, then now is the time to get onboard. The introduction of
adaptive layout should be a strong indication that in the future we'll be designing
for more device configurations than the three we're currently used to. Attempting
to scale up the existing device specific approach will not be achievable - therefore
implying that autolayout is going to become a requirement.

You should definitely spend some time becoming acquainted with IB in Xcode 6 - it
offers a lot of improvements over previous versions.

The project which accompanies today's post demonstrates setting up a simple
adaptive layout project using storyboards - and you can grab it from the
ShinobiControls github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).

Keep the tweets and comments coming!


sam

# iOS8 Day-by-Day :: Day 8 :: Today Extension

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the
[introduction page](http://www.shinobicontrols.com/ios8daybyday),
but have a read through the rest of this post first!

---

## Introduction

Way back on day two of this blog series we took a look at the new sharing extension -
which is just one of six new extension points on iOS. Today, it's the chance of
the today extension, or widget.

Widgets allow you to add content to the today screen on a device. Until iOS8, this
area has been sacred - with only system apps being allowed to display anything
there. This new extension point will allow you to bring small amounts of relevant
info to your users, in an easily accessible fashion.

The project which accompanies this project is based around the Github user public
event feed. The app itself shows the most recent events, and the today widget
shows just the latest event. Throughout this post you'll learn how to create a
today extension, how to share code with the app, how to share cached data with
the app and how to communicate from the widget to the app.

![](assets/app_no_selection.png)

The code for this project is available on Github at
[github.com/ShinobiControls/iO8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).


## Creating a widget

Like all other extensions, widgets have to be distributed as part of a host app
and therefore Xcode provides an extension to add a today extension target to
an existing project. This sets you up with a good foundation for a widget.

![Today extension template](assets/today_extension_target.png)

At its heart, a widget is just a view controller which gets displayed within the
context of the today overlay. The Xcode template includes a view controller, so
you can kick off by implementing the same things that you normally would within
that.

The Xcode template also includes a storyboard, already wired in, containing a
simple "Hello World" label. If your layout permits, using a storyboard will
allow you to create a layout which works well for a widget. It's certainly worth
using autolayout when designing your layout, as then it will cope well with
different devices.

Part of the difficulty using a storyboard for this design is that in order to
work well with the visual effects used on the today screen, your view should be
transparent. Therefore you can be building a view without really being able to
see it.

By default, a widget has a wide left margin - which will not be part of your
view controller's view. In order to alter this, a new protocol has been
introduced - `NCWidgetProviding`. This contains methods which allow you to
customise both the behaviour and the appearance of the widget. One of the
methods on this protocol is `widgetMarginInsetsForProposedMarginInsets()` which
passed you the default margin insets, and allows you to return your own version.
In the __GitHubToday__ sample project, the following override is used:

    func widgetMarginInsetsForProposedMarginInsets(defaultMarginInsets: UIEdgeInsets) -> UIEdgeInsets {
      let newInsets = UIEdgeInsets(top: defaultMarginInsets.top, left: defaultMarginInsets.left-30,
                                   bottom: defaultMarginInsets.bottom, right: defaultMarginInsets.right)
      return newInsets
    }

This extends the widget 30 points to the left. The design uses this space for
an icon which represents the type of event:

![](assets/github_today_margin_layout.png)

The other method on `NCWidgetProviding` is called by the system to ask whether
there are any updates available for the widget. This allows you to discover
whether there are any updates available, update the layout if necessary, and to
let the system know the result. The method is
`widgetPerformUpdateWithCompletionHandler(completionHandler:)` and you will see
a sample implementation of it from __GitHubToday__ later in the article.

First of all, you need to address a couple of issues, the first being how to
share code between the parent app and the widget.


## Sharing code with the parent app

__GitHubToday__ makes a network request to the Github API, and then parses the
resulting JSON to extract the content it needs to display. This process would
effectively be repeated by the widget as well as the app itself - but copying
the same code between two projects is incredibly inefficient. One option would
be to add the source files to both targets:

![Code in two targets](assets/code_in_two_targets.png)

This approach will definitely work, but will result in the same functionality
being created in two binaries. Luckily, there's a better way. iOS8 introduces
the concept of a dynamically library, and a widget can use the same library
as the host app. Therefore the best approach is to create a dynamic framework,
and put all the common code in there.

This article is not primarily about dynamic frameworks, so won't go in to detail
about how to create or use them, but once you've created them, you can move
any shared code into it. For example, in __GitHubToday__, the entire model
layer and networking implementation is all packaged into a dynamic framework.
This includes the `GitHubEvent` class, along with `GitHubDataProvider`, which
is used to make the network request itself.

Being able to share code between the app and the widget is really helpful, but
widgets need to be super responsive - setting off a network operation each time
the today screen comes in to view is not going to give the fast, snappy user
experience you desire. In the next section you'll learn how you can improve
upon this by creating a cache which can be shared between the app and the
widget.


## Sharing a cache with the parent app

Since a widget is an extension it's not allowed access to its own disc space,
but it can use a shared container. If you remember back to day 2 of this
series, you learnt how to create a shared container which both an extension and
its host app can write to. There it was only used as a cache for a
`NSURLSession` background task, but you can also use it as a shared cache,
between the app and the widget.

You can obviously store files in this container, so you could create an
SQLite database, or use CoreData, but the simplest approach here is to use
`NSUserDefaults` as a key-value store.

Since the only data that the GitHubToday widget ever needs is the latest event,
then you can store a `GitHubEvent` object in an `NSUserDefaults` file, which
can live in the shared container. When the widget first opens then it can
populate itself from this cached event, and then update the cache (and the
view) when the network operation completes.

The following class (which exists in the common dynamic framework) demonstrates
the behaviour of a simple cache:

    let mostRecentEventCacheKey = "GitHubToday.mostRecentEvent"
    public class GitHubEventCache {
      private var userDefaults: NSUserDefaults

      public init(userDefaults: NSUserDefaults) {
        self.userDefaults = userDefaults
      }

      public var mostRecentEvent: GitHubEvent? {
      get {
        if let data = userDefaults.objectForKey(mostRecentEventCacheKey) as? NSData {
          if let event = NSKeyedUnarchiver.unarchiveObjectWithData(data) as? GitHubEvent {
            return event
          }
        }
        return nil
      }
      set {
        if let event = newValue {
          let data = NSKeyedArchiver.archivedDataWithRootObject(event)
          userDefaults.setObject(data, forKey: mostRecentEventCacheKey)
        } else {
          userDefaults.removeObjectForKey(mostRecentEventCacheKey)
        }
      }
      }

    }

If defines a property `mostRecentEvent`, which is pulled from the `userDefaults`
if it exists. It also ensures that the event is pushed back there when it is
updated. It's important that `GitHubEvent` implements the `NSCoding` protocol,
so that the keyed archiver knows how to archive and unarchive it.

The `GitHubEventCache` requires an `NSUserDefaults` object to read and write to.
In order that this can be shared between the app and the extension, this must
be created in the shared container using the `NSUserDefaults(suiteName:)`
initializer:

    let mostRecentEventCache = GitHubEventCache(userDefaults: NSUserDefaults(suiteName: "group.GitHubToday"))

Once you have created a cache in the widget's view controller then you can
use it to populate the view in `viewDidLoad()`:

    let mostRecentEventCache = GitHubEventCache(userDefaults: NSUserDefaults(suiteName: "group.GitHubToday")!)
    var currentEvent: GitHubEvent? {
    didSet {
      dispatch_async(dispatch_get_main_queue()) {
        if let event = self.currentEvent {
          self.typeLabel.text = event.eventType.icon
          self.repoNameLabel.text = event.repoName
        } else {
          self.typeLabel.text = ""
          self.repoNameLabel.text = ""
        }
      }
    }
    }

    override func viewDidLoad() {
      super.viewDidLoad()
      currentEvent = mostRecentEventCache.mostRecentEvent
    }


The system will call the `widgetPerformUpdateWithCompletionHandler()` method
once the widget had been displayed, and at this point you can kick off a network
request to ensure that the latest data is displayed:

    func widgetPerformUpdateWithCompletionHandler(completionHandler: ((NCUpdateResult) -> Void)!) {
      dataProvider.getEvents("sammyd", callback: {
        events in
        let newestEvent = events[0]
        if newestEvent != self.currentEvent {
          self.currentEvent = newestEvent
          self.mostRecentEventCache.mostRecentEvent = newestEvent
          completionHandler(.NewData)
        } else {
          completionHandler(.NoData)
        }

        })
    }

Note that here if the latest event you receive from the web service is different
to the one you are currently displaying then you can update the view and then
tell the system that you have new data, by calling
`completionHandler(.NewData)`. If you don't receive new data then you can
instead call `completionHandler(.NoData)`.

Using this caching approach means that you can display the latest data when
appropriate, but also maintain the responsiveness and user experience required
of a today widget.

Obviously this implementation of a cache is incredibly simple - you can build
as much complexity as you want in to the cache. Note that in the main app, when
a network request is completed, the latest result is pushed into the cache,
ensuring that the widget will always start by displaying the most recently
downloaded data, whether it be from the app or the widget itself.

## Navigating back to the parent app

The standard user story for a widget is that a user would look at the summary
and if they want more info, then they can tap the appropriate part of the
widget. In order to achieve this, then you can utilise the existing iOS
URL functionality.

You can define a URL scheme in the __Info__ section of the app's target:

![Defining URL Scheme](assets/defining_url_scheme.png)

As is standard when defining a URL scheme for an app, you also need to implement
the appropriate method in you app delegate:

    func application(application: UIApplication, openURL url: NSURL, sourceApplication: String?, annotation: AnyObject?) -> Bool {
      if let navCtlr = window?.rootViewController as? UINavigationController,
         let tableCtlr = navCtlr.topViewController as? TableViewController,
         let eventId = url.lastPathComponent!.toInt() {
          tableCtlr.scrollToAndHighlightEvent(eventId)
      }
      return true
    }

This here will attempt to scroll to and highlight the cell in the table view
which represents the event with the given ID.

Now that you've got a URL scheme set up, you can use the `openURL()` method on
the `extensionContext` to link from the widget to the relevant row in the app:

    @IBAction func handleMoreButtonTapped(sender: AnyObject) {
      let url = NSURL(scheme: "githubtoday", host: nil, path: "/\(currentEvent?.id)")
      extensionContext?.openURL(url!, completionHandler: nil)
    }

![](assets/today_extension.png)
![](assets/app_selected_row.png)


## Conclusion

All the extensions are a really cool new feature of iOS8 - they represent the
beginning of Apple opening up the operating system for devs. The today extension
could be hugely powerful - offering the chance to really improve the user
experience. However, it's important to use it wisely. If there's a massive
influx of mediocre widgets, then users might get annoyed enough not to trust
any. Since they affect a core area of their device usage, widgets need to be
good citizens.

The code for this app and widget is available on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
Feel free to grab it, try it and break it. Do let me know how you get on - I'm
really interested to see what widgets I'm going to be adding to my today
screen in the coming months - I'm [@iwantmyrealname](https://twitter.com/iwantmyrealname)


sam
# iOS8 Day-by-Day :: Day 9 :: Designated Initialisers

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

The concept of designated initialisers is not new to the Cocoa world - they have
exist in objective-C, but somewhat informally. Swift formalises class initialisation,
both in terms of what the different initialisation methods should do, and the
order in which things should be done.

In order to ease interoperability with objective-C, there is also a little more
formalisation there too.

In this post you'll learn a bit about how initialisation works in Swift, with
an explanation of what designated initialisers are, and how they related to
convenience initialisers.

The accompanying code for this project is part of an Xcode playground - and is
available in the repo on github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
You should be able to just open it up and see the live-run results.

## Creating objects

Initialisers are used to instantiate an instance of a class or a struct. There are
two types of initialiser:

- __Designated__ This is responsible for preparing all the properties, and calling
the superclass' initialiser, allowing it to do the same.
- __Convenience__ Don't have to directly prepare and instance state, but must
call a designated initialiser. Cannot call an initialiser of the superclass.

For example:

    class Person {
      var name: String
      var age: Int?
      var consideredDangerous = false

      init(name: String, age: Int?) {
        self.name = name
        self.age = age
      }
    }

This is a class which has 3 properties. `init(name:,age:)` is a designated
initialiser, and therefore it is responsible for ensuring that all properties have
been correctly initialised. In the example above that actually only means that it
must set a value for the `name` property. This is because optionals will be set
to `nil` by default, and `consideredDangerous` is set inline.

Since the age is optional, we might want to offer another initialiser which just
accepts a name. One option would be to make another designated initialiser:


    init(name: String) {
      self.name = name
    }

This is perfectly acceptable, but it is actually repeating the same code as in
the previous designated initialiser. Should you decide to store uppercase names,
then you'd have to change both initialisers. This is where the concept of initialiser
chaining comes in - which is the pattern established with convenience initialisers.

### Convenience Initialisers

Convenience initialisers are denoted by the use of the `convenience` keyword, and
they __must__ call a designated initialiser:

    convenience init(name: String) {
      self.init(name: name, age: nil)
    }

This method now has the desired behaviour - it only requires a name, and delegates
the actual initialisation to a designated initialiser. Convenience initialisers
__cannot__ call the super class, but __must__ call a designated initialiser in the
same class.


### Subclassing

When you create a subclass then in addition to the aforementioned rules associated
with designated initialisers, you are also required to call a designated
initialiser of the superclass.

Look at the following example - a ninja is clearly a person, but they have a
collection of weapons, defined by the accompanying enum:

    class Ninja: Person {
      var weapons: [Weapon]?
    }

    enum Weapon {
      case Katana, Tsuba, Shuriken, Kusarigama, Fukiya
    }

The `Ninja` class definition doesn't currently have an initialiser, and since
the only additional property is an optional (and thus defaults to nil) it isn't
a requirement to have one. However, it'd be nice to add one which allows setting
the weapons array at initialisation time:

    init(name: String, age: Int?, weapons: [Weapon]?) {
      self.weapons = weapons

      super.init(name: name, age: age)

      self.consideredDangerous = true
    }

This demonstrates the rules of how a designated initialiser must be formed in
Swift:

1. Any properties on the subclass must be initialised correctly. Here it's not
strictly necessary since `weapons` is an optional type.
2. Once the current object's properties are all initialised, there __must__ be
a call to a designated initialiser on the superclass.
3. You can then update any properties inherited from the superclass.

This order is very important, and changing it will result in compiler errors. Note
that the order is different to the ordering used in subclass initialisers in
objective-C, where the call to the superclass is the first instruction.

You can add convenience initialisers to subclasses as well, but they must call
a designated initialiser of the same class. They __cannnot__ call an initialiser
of a superclass:

    convenience init(name: String) {
      self.init(name: name, age: nil, weapons: nil)
    }

This results in you being able to create ninjas in 2 ways:

    let tina = Ninja(name: "tina", age: 23, weapons: [.Fukiya, .Tsuba])
    let trevor = Ninja(name: "trevor")


## Usage in objective-C

Objective-C has the notion of designated initialisers - but in an informal context.
In order to enable full interoperability between objective-C and Swift, there is
a macro with which you can annotate your objective-C initialisers:
`NS_DESIGNATED_INITIALIZER`:

    - (instancetype)init NS_DESIGNATED_INITIALIZER;

By using this, then all other initialisers in your class will be interpreted as
being convenience initialisers. The same rules apply with objective-C initialisers
as their Swift counterparts.

## Conclusion

The designated initialiser pattern has existed in the Cocoa world for a long time,
but Swift formalises it somewhat. You'll need to fully understand it and what
is required of you as a developer in order to create your own classes and subclasses
in Swift.

It's also definitely worth adopting the new macro in any new objective-C that you
write, particularly if you want it to be interoperable with Swift code.

The code which accompanies this post is in the form of an Xcode 6 playground -
and demonstrates how the different patterns work. It is part of the day-by-day
repo on the ShinobiControls github at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
If you have any questions about this topic, then Apple's Swift book is very
thorough, or feel free to grab me on twitter - [@iwanymyrealname](https://twitter.com/iwanymyrealname)


sam
# iOS8 Day-by-Day :: Day 10 :: Xcode 6 Playgrounds

This post is part of a daily series of posts introducing the most exciting new
parts of iOS8 for developers - [#iOS8DayByDay](https://twitter.com/search?q=%23iOS8DayByDay).
To see the posts you've missed check out the [index page](http://shinobicontrols.com/iOS8DayByDay),
but have a read through the rest of this post first!

---

## Introduction

Playgrounds are a completely new concept in Xcode 6 - bringing the world of a
completely interactive code development environment with the powerful new language
that is Swift. Using a playground feels very much like a powered-up REPL - combining
the persistence of a source code file with the immediate response of a REPL.

Playgrounds are really easy to get started with - in fact when you open Xcode 6
there is an option to create a new playground. You can choose either an iOS playground
or an OSX playground, and they only support writing in Swift.

Today's article won't cover many of the basics of playgrounds - it's not difficult
to get started, but will instead cover some of the more advanced features available
through the __XCPlayground__ framework.

The accompanying project is itself a playground, and is available in the ShinobiControls
github repo at
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
You'll notice that there are two projects within this repo - one for iOS, one for
OSX.

> __Note__: At the time of publication, not all the features are available for
> iOS (beta 4 of Xcode 6). Therefore, the OSX playground is provided for reference.
> The code is very similar - with like-for-like exchanges where possible. The code
> snippets in this article will refer to the iOS version.

The aim of the playground project is to create a view which can draw a cycloid.
A cycloid is the name of the curve which is traced by a point on the edge of a
wheel as it rotates. This development process is very representative of what you
could use a playground for. You can read more about cyloids on
[Wikipedia](http://en.wikipedia.org/wiki/Cycloid), and the following image (also
from Wikipedia) gives you an idea of what you're going to try and create:

![Cycloid](assets/Cycloid_f.gif)

## Interactive Coding & Timelines

As has already been mentioned, playgrounds allow for instantaneous feedback from
code as you write it. This makes it ideal for algorithm development. In the
centroid example, we can use high-school geometry to calculate the `x` and `y`
positions of the point on the rim of the wheel for a given angle:

    let radius = 10.0
    for circleProp in 1...100 {
      let alpha = Double(circleProp) / 100.0 * 2.0 * M_PI
      let y = radius * (1 - cos(alpha))
      let x = radius * (alpha - sin(alpha))
    }

This code loops through 100 samples of the angle of rotation of the circle and
calculates the location of the point for each of them. If you look at this code
in the playground you'll see that over on the right-hand side it tells you that
each line was executed 100 times (as you would expect):

![Executed 100 times](assets/executed_100_times.png)

That in itself is not particularly ground-breaking, but if you mouse-over the
quicklook gutter then you'll see a couple of icons appearing - a quicklook eye
and a plus for __Value History__:

![Value History](assets/value_history.png)

If you click this button then the assistant editor will open with a timeline
view, containing a graph of these values over time:

![Timeline for x and y](assets/timeline_xy.png)

The timeline will automatically add reassignments to variables of the same name.
If you want to specify that a particular value should be added to a given
timeline chart you can use the `XCPCaptureValue(identifier:, value:)` method.
This is part of the __XCPlayground__ framework, so you'll need to import that:

    import XCPlayground

Any time that you call `XCPCaptureValue()`, it'll be added to the timeline
representation for the given string identifier. i.e. it'll be added to the end
of a chart if one exists for the given name (and the type can be plotted). If
the identifier has not yet been seen then a new view will appear in the timeline
assistant editor and will be populated appropriately for the given type.

You can add other types to the timeline as well, including views, bezier paths,
colors, strings, arrays, dictionaries etc. In fact pretty much anything which
has an associated quick look. However, how do you add something which doesn't
have a quick look representation? In the next section you'll learn how to do
this.

## Custom QuickLook

Now that you're happy with the algorithm itself, you'll want to build a class
to contain the functionality. You can do this within a playground as well, and
they offer some additional tools for making the experience great.

With the cycloid example, the initializer requires a radius and number of
rotations:

    init(radius: Double, numberOfRotations: Double = 2.5) {
      self.radius = radius
      self.numberOfRotations = numberOfRotations
      super.init()
    }

And the previously developed algorithm is used in the `generateDatapoint()`
method:

    func generateDatapoint(angle: Double) -> CGPoint {
      let y = radius * (1 - cos(angle))
      let x =  radius * (angle - sin(angle))
      return CGPoint(x: CGFloat(x), y: CGFloat(y))
    }

So to actually create the points which make up the cycloid path you create the
following method:

    func pointsForCycloid(numberSamples: UInt) -> [CGPoint] {
      var dataPoints = [CGPoint]()
      for sampleIndex in 0..<numberSamples {
        let angle = Double(sampleIndex) / Double(numberSamples) * 2.0 * M_PI * numberOfRotations
        dataPoints.append(generateDatapoint(angle))
      }
      return dataPoints
    }

OK, so you think that you've got this class working correctly, but how can you
check? Well, if your class inherits from `NSObject` then you can implement the
`debugQuickLookObject()` method to return something that the playground can
visualize. The objects you can return include bezier paths, strings, colors and
images.

Since you're dealing with `CGPoint` objects here then a bezier path would be
ideal. The following method will create a bezier path from using the result of
the `pointsForCycloid()` method:

    func bezierPath(numberSamples: UInt) -> UIBezierPath {
      let bezierPath = UIBezierPath()
      bezierPath.moveToPoint(CGPoint.zeroPoint)
      for point in pointsForCycloid(numberSamples) {
        bezierPath.addLineToPoint(point)
      }
      return bezierPath
    }

This means that the `debugQuickLookObject()` method is as simple as:

    func debugQuickLookObject() -> AnyObject? {
      return bezierPath(100)
    }

To see this in action, simple instantiate one of these `Cycloid` objects:

    let c = Cycloid(radius: 50, numberOfRotations: 3)

You can either click the quicklook icon to see the result in a popover:

![Quicklook Cycloid](assets/quicklook_cycloid.png)

Or, like you did with the values of `x` and `y`, you can add it to the timeline
so that it will stay there and get updated each time the playground re-evaluates
:

![Timeline Cycloid](assets/timeline_cycloid.png)

This is starting to look pretty cool now - you've got a class which will create
the cycloid path for you. In the next section you're going to see how to use
this to create a view which animated a wheel drawing this path.

## Custom View Development

Creating custom views can be a really slow process in Xcode - although this has
improved with the ability to do live rendering in interface builder. Even so,
you are often required to build your project and run it up on a simulator before
you can see what it actually looks like. This makes for a slow iterative loop -
speeding this up could offer massive gains in productivity. Even just the
ability to quicklook a view in playgrounds really can help here, but that's just
scratching the surface of what's possible.

> __Note:__ Remember throughout this section that at the time of publication,
animation of `UIView` in playgrounds was not supported. Therefore, in order to
see it in action, use the OSX version instead. It is very similar code, with a
few platform differences (including coordinate system differences).

The sample playground includes a `UIView` subclass called `AnimatingCycloidView`.
This uses the previously created `Cycloid` class to determine the path of the
appropriate cycloid and draws it on screen using a `CAShapeLayer`.

    func createCycloidLayer() -> CAShapeLayer {
      let layer = CAShapeLayer()
      layer.bounds = self.bounds
      layer.position = CGPoint(x: self.bounds.width / 2.0, y: self.bounds.height / 2.0)
      layer.path = self.cycloid.bezierPath(100).CGPath
      layer.fillColor = UIColor.clearColor().CGColor
      layer.strokeColor = UIColor.blueColor().CGColor
      layer.lineWidth = 3.0
      
      return layer
    }

A similar method is used to create the wheel. Since this is is a `UIView` you
get a quicklook for free:

    let view = AnimatingCycloidView(frame: CGRect(x: 0, y: 0, width: 700, height: 100))

![Quicklook Cycloid View](assets/cycloid_view_quicklook.png)

However, you want to be able to animate the wheel to trace the cycloid path. The
animation method is fairly standard, and just uses `CABasicAnimation` to rotate
and translate the wheel simultaneously:

    func beginAnimation() {
      self.wheelLayer.setValue(-2 * M_PI * self.cycloid.numberOfRotations, forKeyPath: "transform.rotation.z")
      self.wheelLayer.setValue(self.bounds.width, forKeyPath: "position.x")
      self.cycloidLayer.strokeEnd = 1.0
      
      CATransaction.begin()
      CATransaction.setAnimationDuration(6.0)
      
      let animation = CABasicAnimation(keyPath: "transform.rotation.z")
      animation.fromValue = 0
      animation.toValue   = -2 * M_PI * cycloid.numberOfRotations
      
      let translation = CABasicAnimation(keyPath: "position.x")
      translation.fromValue = 0
      translation.toValue   = self.bounds.width
      
      let animationGroup = CAAnimationGroup()
      animationGroup.animations = [animation, translation]
      animationGroup.timingFunction = CAMediaTimingFunction(name: kCAMediaTimingFunctionLinear)
      animationGroup.removedOnCompletion = false
      
      wheelLayer.addAnimation(animationGroup, forKey: "wheelSpin")
      
      CATransaction.commit()
    }

Try adding the `view` to the timeline with the __Value History__ button and then
watching what happens. You'll see the cycloid view in the timeline, but only in
its completed state:

![Cycloid after animation](assets/cycloid_after_animation.png)

It would be really helpful if you could see the animation happening. Well, the
__XCPlayground__ has a function which can help you out - in the form of
`XCPShowView()`. This takes an identifier and a view object:

    XCPShowView("CycloidView", view)

This function automatically adds a view to the timeline, and then delays the end
of execution within the timeline, until the timeout value specified in the lower
right hand corner of the timeline:

![Timeline Timeout](assets/timeline_timeout.png)

You will now see the wheel animating across the view. You can also then use the
slider at the bottom of the timeline to track backwards and forwards in time.
The frames of the view animation are captured so you can see exactly how the
animation is behaving.

![Cycloid Animation 1](assets/cycloid_animation_1.png)
![Cycloid Animation 2](assets/cycloid_animation_2.png)
![Cycloid Animation 3](assets/cycloid_animation_3.png)
![Cycloid Animation 4](assets/cycloid_animation_4.png)
![Cycloid Animation 5](assets/cycloid_animation_5.png)

The `XCPShowView()` method is using a method called
`XCPSetExecutionShouldContinueIndefinitely` under the hood. This method allows
the playground process to continue until either the timeline timeout is reached,
or the playground source has changed - at which point the code will be re-run.

## Conclusion

Playgrounds offer the potential to be really very useful. They are certainly
great for learning Swift - but in that respect they don't offer a lot more than
the REPL does. Once you add the full force of the Cocoa and CocoaTouch APIs then
there really is a lot to play with. Even in the the short sample project, it was
possible to go from building an algorithm from simple mathematical principles
through to designing a class to encompass that functionality, right up to
building a view containing fairly complex animations. At no point do you have to
consider any of the mechanics of interacting with an app, which is of huge
importance when iterating quickly.

I encourage you to jump in and muck around in a playground if you haven't
already. Even without some of the more advanced topics covered here today, they
offer huge value.

Don't forget that the source code which accompanies today's article is on the
ShinobiControls github at 
[github.com/ShinobiControls/iOS8-day-by-day](https://github.com/ShinobiControls/iOS8-day-by-day).
Feel free to grab it and gimme a shout on twitter if you have any questions or
complaints - I'm [@iwantmyrealname](https://twitter.com/iwantmyrealname).

sam
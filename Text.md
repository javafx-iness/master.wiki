Problems/ limitations with current text.

You cannot do hit testing on current Text. That is, given an x-y coordinate on a screen of text, which presumably represents a mouse click location, you cannot get the offset into the characters at that x,y.  This is a necessary part of writing a rich text editor. There are other issues around LineBreakMeasurer (not present!) but this one alone is a enough to scuttle our effort. 

START UPDATE ! :

Many thanks to a reader who pointed out that you can do hit testing on the Text node, which is true. I see I am not being clear enough here in expressing the nature of the limitation. (This is just a makeshift free, public place to do a brain dump over a certain thread in a certain user group.)

Here are a couple of bug reports which discuss the same issue we are having and which best provide the background I left out:

https://bugs.openjdk.java.net/browse/JDK-8092278
and 
https://bugs.openjdk.java.net/browse/JDK-8090775


END UPDATE !

Since it's not provided in the API then another approach is to get access to the glyphs or graphemes (a term of art, meaning roughly, the aggregate glyphs which constitute a character as perceived by the user for example, a U -glyph one and its um-let -glyph two ). With access to those, you can try to compute the offset by summing the glyphs in a glyph vector from, say, the start of the line. 

Unfortunately none of that is available either and anyway it's already a harder problem than most consumers (developers) of JavaFX would want to deal with. 

The missing information is available in the com.sun packages, but those packages are inaccessible to devs. Oracle in the form of Oracle developers on the javafx mailing list, has indicated that it has no intention of exposing these missing methods as APIs in the future. 

The fact that the information is available in the com.sun packages means that any independent effort to expose them would essentially be a duplication of the code in those packages. Doing that makes no sense at all. It would essentially constitute  a fork of Java Text capabilities, with all that implies.

If we made the heroic effort to create an independent text library, the likely consequences and results are discouraging, namely 1 and 2 below:

1) It's clearly a level of effort which would require many people working full time. And not just people, but experts. People make a living of being programming experts in all things text, text layout and font, glyph, rasterizer etc. It's the central programming activity of their careers. None of us (I assume) are such a thing nor is any of us looking for second career path.

2) It's requires perpetual effort of the above type programmers. For example, since I first posted to the javafx mailing list, I have learned that libraries named Harfbuzz and to a lesser extent Pango are the defacto standards for text / glyph rendering and all of Java is either using it now or moving or trying to move to it, in the case of awt.text. It is the renderer for all of Linux and even Apple is looking to switch to it. I don't know to what extent Microsoft is utilizing it, but their lawyers have them referencing it in their licensing section for Windows 10 so it's in there to some extent. 

There was a discussion of rewriting even the awt.text to use it but I don't know if that actually happened or not. I could try to figure it out from the OpenJDK I suppose.

The point here is what would be needed is a JNI bridge to Harfbuzz/Pango, but wait! that is just what is in JavaFX already! What's more, Harfbuzz, like any good library is continually being improved and each release on their part necessitates a corresponding integration effort on the part of Java. So the Harfbuzz libraries which are in JavaFX 9 are not the same as the ones which will be in JavaFX 10. So the job's never done. 





So overall, our situation is this: we are not the usual case of some devs wanting X widget in Java but there is no X widget so we ourselves write X widget and later it's taken up by the community and maybe even integrated into JavaFX. Examples of this are charting libraries and other efforts which were around Swing. 

Even though our issue could be framed starting with the words "JavaFX lacks an API for..." it is NOT a mere addition to the existing API we want, it is more precisely a fork so long as Oracle goes one way and we (try to) go another. 

Suggestions we just collectively roll up our sleeves and make a contribution are therefore somewhat misguided and mischaracterize the effort, ongoing commitment and true nature of the proposed changes. 

I personally at this point see no way forward. I have never been able to elicit much of anything in the way of a discussion as to why certain decisions are made in Java and if a large number of other devs hadn't chimed in on my thread with +1s, I wouldn't even know that Oracle has no plans to make any changes.

Thanks to those other javafx mailing list participants, we know have absolutely critical knowledge and I am very grateful for that, even if the news is only bad.

Unfortunately it appears that we will have to "go native" and leave JavaFX behind. I haven't stopped thinking about this problem and there may be more than one way to skin this cat, but right now, that is where I am at. 

I have made my reasoning as clear as I can and I would love a rebuttal which shows me why I am  just wrong here. 



# CSS Portable Documentation!

## About
CSS Portable was created by Shawn Clake to serve as a light weight, non-instrusive, modular CSS library. While working on many projects as a hobbiest and freelancer, I found I typically needed the same subset of CSS classes without needing the full fledged feature set of a renowned library like Bootstrap. For example, I always found myself needing some simple container classes, font classes, and vertical centre classes, to name just a few.

Some of these classes are very basic to build over and over, but others can be tricky to remember off hand such as vertical centre, fancy buttons, and fixed navigation bars. I decided to build myself a library for these types of classes. I have a few design constraints in mind while I undergo this process.
* Each CSS file must be extremely light weight. No more than 30 classes should be in any given file.
* Each CSS file should not depend on having any other CSS file linked other than core.css.
* Each class should be generic and built to be more specific as you add more classes to an element.
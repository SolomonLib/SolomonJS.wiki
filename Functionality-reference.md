<h4>Current: 0.0.4pa</h4>
<h1>Solomon.js api</h1>

***Functions as of v0.0.4***
* $g - Calls generate. USE: `$g(target, typeOf, value, id, class, alt)`
* $img - calls g to generate an img quickly. `$img(t,s,a,cn,id)`
* $p - calls g to generate a p tag quickly. `$p(t,c,cn,id)`
* $h - calls g to generate a heading. `$h(n,t,c,cn,id)`
* $d - calls g to generate a div. `$d(t,cn,id)`
* $hr - calls g to generate a horizontal rule. `$hr(t,cn,id)`
* $nav - calls g to generate a semantic nav. `$nav(t,cn,id)`
* $na - calls g to generate an anchor tag. Mostly used for readability in navs. `$na(t,c,ln,cn,id)`
* $a - calls g to generate an anchor tag. `$a(t,c,ln,cn,ud)`
* $i - calls another function x times. `$i(function,repeats)`
       NOTE: Can be used on regular functions and Solomon functions and methods.

***Anchor logic (A, NA)***

Anchors generators take in a set of arguments, namely:
1. target
2. content(the text content of the link)
3. link(ln)(where the link is anchored to)
4. Class(cn)
5. id


**terms**

link(ln): Used mostly in anchor generators. 
target(t): Where something will occur or be placed
typeOf: The type of event or element
value: the value
id: the id attached to an element
class(cn): the class of the element
alt(a): either alt text or hrefs depending on type.
source(s): The origin of an image or script.
number(n): a number or in the case of $h, the heading number. (EG $h(2) is an h2)

***Coming soon***
*  Semantics. - Specific generators for semantic html tags.
*  Streamlined dom manipulation based a11y generation.
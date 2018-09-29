<h4>Current: 0.0.5pa fix1</h4>
<h1>Solomon.js api</h1>

***QUICK START(local)***
1. Drag and drop SolomonJS to your project file or cdn server.
2. Add `<script src=[location]></script>` at the top of your html body.
3. Add `id="root"` to your <body> tag. (Important for core functionality)(This can then be called as `body` whenever needed)
4. Done! Happy coding.

***Functions as of v0.0.5***
* $g - Calls generate. USE: `$g(target, typeOf, value, id, class, alt)`
* $img - calls g to generate an img quickly. `$img(t,s,a,cn,id)`
* $p - calls g to generate a p tag quickly. `$p(t,c,cn,id)`
* $h - calls g to generate a heading. `$h(n,t,c,cn,id)`
* $d - calls g to generate a div. `$d(t,cn,id)`
* $hr - calls g to generate a horizontal rule. `$hr(t,cn,id)`
* $nav - calls g to generate a semantic nav. `$nav(t,cn,id)`
* $na - calls g to generate an anchor tag. Mostly used for readability in navs. `$na(t,c,ln,cn,id)`
* $a - calls g to generate an anchor tag. `$a(t,c,ln,cn,id)`
* $header - generates a default header template. `$header()`

***header generation***

This will generate a very simple generic header with no content. The containing div has the id of `header`,
and inside there are 2 more divs, `logoHold` (for logos and titles), and `navHold` for containing the nav.
The function will also generate a nav with the id `headNav`.

This functionality was mostly added for the sake of quickly making a universal header. E.G.
```
$header();

$img(pullID('logoHold'),"../imgs/logo.png", "Corporate logo","","logo");

$a(pullID('headNAv'),"home","index.html","","homeButton");
```

and abra kadabra you have a simple universal header.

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

***Generic functionality***

Some generic functionality comes with SolomonJS for the purpose of increasing readability. Below is a list of generics.

* gen(input) - simply generates a new dom node based on input.
* pullID(id) - select and returns the selected dom node by id.
* pullCN(cn) - selects and returns the selected dom node(s) by class.
* "body" - a generic variable that selects the root of the page (See quick start for more.)
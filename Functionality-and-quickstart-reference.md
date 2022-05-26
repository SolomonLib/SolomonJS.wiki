<h1>Solomon.js api</h1>

***QUICK START(local)***
1. Drag and drop SolomonJS to your project file or cdn server.
2. Add `<script src=[location]></script>` at the top of your html body.
3. Add `id="root"` to your <body> tag. (Important for core functionality)(This can then be called as `body` whenever needed)
4. Done! Happy coding.

***Functions***
* $img - Calls g to generate an img quickly. `$img(t,s,identity,alt,identity2)`
* $p - Calls g to generate a p tag quickly. `$p(t,c,identity,identity2)`
* $h - Calls g to generate a heading. `$h(n,t,c,identity,identity2)`
* $d - Calls g to generate a div. `$d(t,identity,identity2)`
* $hr - Calls g to generate a horizontal rule. `$hr(t,identity,identity2)`
* $nav - Calls g to generate a semantic nav. `$nav(t,identity,identity2)` 
* $na - Calls g to generate an anchor tag. Mostly used for readability in navs. `$na(t,c,ln,identity,identity2)`
* $a - Calls g to generate an anchor tag. `$a(t,c,ln,identity,identity2)`
* $header - generates a default header template. `$header()` [see bulk generators page of the wiki]
* $foot - generates a simple configurable footer. `$foot(c,nav,pos)` [see bulk generators page of the wiki]
* $b - Calls g to generate a button. `$nav(t,c,oc,identity,identity2)` [onclick should be a function]
* $sel - Calls g to generate a select tag. `$sel(t,identity,identity2)`
* $opt - Calls g to generate an option tag. `$opt(t,c,identity,identity2)`
* $l - Calls g to generate a list based on the type param. `$l(type,t,c,identity,identity2)` [type should be in quotes. E.G. "ul"]
* $li - Calls g to generate a list item. `$li(t,c,identity,identity2)`
* $script - Calls g to generate an html script tag. `$script(t,c,identity,identity2,src)` [src will set the src="<target>" in the tag, content(c) is for inline scripting]
* $form - Calls g to generate a form. `$(t,identity,identity2,action,method,name)` [[See here for attributes](https://www.w3schools.com/TAGs/tag_form.asp)]
* $input - Calls g to generate an input. `$(t,c,identity,identity2,type,name)` [[See here for types](https://www.w3schools.com/TAGs/tag_input.asp)]
* $area - Generates a label then calls g to generate a textarea. `$(t,c,identity,identity2,label)`


***Anchor logic (A, NA)***

Anchors generators take in a set of arguments, namely:
1. target
2. content(the text content of the link)
3. link(ln)(where the link is anchored to)
4. Class(cn)
5. id


**terms**

content(c): Content of a node.

link(ln): Used mostly in anchor generators. 

target(t): Where something will occur or be placed

typeOf: The type of event or element

value: The value

identity/identity2: Class or ID of an element. Identities can be either id or class, denoted by # for id and . for class, similar to css.

alt(a): Either alt text or hrefs depending on type.

source(s): The origin of an image or script.

number(n): A number or in the case of $h, the heading number. (EG $h(2) is an h2)

onclick(oc): What will occur when the button is clicked.


***The router***

The router is a a feature added in a2.0.0 allowing you to create single-page web-apps without the need for complex tech or heavy libraries. See [the wiki router page](https://github.com/JessiMcKissick/SolomonJS/wiki/Router) for more information and use.

***Coming soon***
*  Semantics. - Specific generators for semantic html tags.
*  Streamlined dom manipulation based a11y generation.


***Further reading***
* [Generics](https://github.com/DavidMcKissick/SolomonJS/wiki/Generics) - Simple generic functionality primarily used internally.
* [Bulk generators](https://github.com/DavidMcKissick/SolomonJS/wiki/Bulk-generators) - Generation of large element blocks.
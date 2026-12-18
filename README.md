This is a template for Oxford Mathematics 4th year disserations. It is derived from my pre-existing [template for BSPs](https://github.com/goocio/BSP). This is not an official template, but it is designed to fit all of the official guidance given for said dissertations.



## Provided features

Something I *can't* provide is the SVG file of the Oxford logo, due to copyright/trademark reasons. However, [one can find it publicly on the Oxford site](https://www.ox.ac.uk/themes/custom/numiko/dist/oxford-logo-DzIWfeXH.svg), and as an Oxford student one is authorised to use it personally for Oxford-affiliated work (such as one's dissertation). If you download it from there, this template expects it to be located at `figures/oxford-logo.svg`.

The provided features are mostly related to styling contents: a title page, footers, environments, a list of notation, correct bibliography format, etc., and therefore you have a decent amount of freedom over some specifics of the parameters such as colors and spacing (search "%FORMAT" in the project; any line with it has some color/spacing option you are free to change). Math is also made copy-pasteable and searchable in the output PDF (in the form of $\LaTeX$ code), conditional on you using the $\LaTeX$-style `\(...\)` for inline math and `\[...\]` for display math instead of the $\TeX$-style `$...$` and `$$...$$` respectively.

There are three settings:
- `color-theorems`, which causes theorems, definitions, proofs, examples, etc. to be placed in colored boxes;
- `subsection-numbering`, which causes theorem numbering to reset every subsection, instead of every section;
- `chapter-pagebreaks`, which causes a pagebreak whenever starting a new chapter. (This is usually the default in $\LaTeX$, but here it has been disabled by default since we have a page limit.)

The class and commands are set up so that any one of these can be passed or not passed without having to change your document's body at all.

Several commands are provided:
- `\startappendices`: set the chapter headings to say "Appendix A) ..." etc. rather than "1) ..." etc.;
- `frontmatter` environment: sets the page styling to be suitable for frontmatter (abstract, table of contents, etc.);
- `backmatter` environment: sets the page styling to be suitable for backmatter (list of notation, bibliography, etc.);
- `\candidatenumber{}`: to be used in preamble to define your candidate number (accordingly, `\author` has been *un*defined, since we are not supposed to give our name);
- `\notationlist{}`: to be used in frontmatter or backmatter (optionally) to put a page containing notation (see `notationtable` environment);
- `notationtable{}` environment: to be used in the argument for `\notationlist` to place a table for defining notation, with an argument for a heading (or use `notationtable*` to have no heading, if you just want one big table);
- `\pref[]{}` (optional argument default: `Theorem`): like \ref except it includes the category of thing being cited in the hyperlink, e.g. if Lemma 2.4.1 is labelled with `\label{lem:handshake}`, then `\pref[Lemma]{lem:handshake}` has "Lemma 2.4.1" *all* hyperlinked, rather than just the "2.4.1" being hyperlinked (if you want a more automated approach to this, look into `cleveref`'s `\cref` or `hyperref`'s `\autoref`; they aren't supplied here because their proper usage requires extensive setup which is highly dependent on the specific user's preferences, and so they are rather infeasible to support in the general context of a template);
- `\eqref[]{}`: is to `amsmath`'s `\eqref` what `\pref` is to `\ref`, in that it makes the entire thing hyperlinked; additionally you can pass an optional argument, in case e.g. if equation (2.6) is labelled with `\label{eq:system of pdes}` and rather than "(2.6)" being hyperlinked you want "system (2.6)" hyperlinked, you can do `\eqref[system]{eq:system of pdes}`;
- several `amsthm` environments: `thm` (theorem), `prop` (proposition), `lem` (lemma), `cor` (corollary), `defn` (definition), `alg` (algorithm), `rmk` (remark), `exmp` (example), `conj` (conjecture), and `proof`. (The `color-theorems` package option technically uses the `tcolorbox` package, instead of `amsthm`, but the class gives it a wrapper so that it is used in an identical manner to the `amsthm` environments.)
- `\flushproof`: to be used between a theorem and its proof (if they are consecutive with each other, i.e., if there's not intervening text) to make their boxes join together smoothly. (If not using the `color-theorems` option, this command does nothing, but is still defined to ensure interchangeability.)

Additionally, a few very useful (i.e. basically essential) commands are defined in `preamble.sty`.



## Customisation

A bare-bones preamble file `preamble.sty` is provided, and you're free to add in your own preamble stuff to that (although it's not likely you'd want to remove much of the stuff that's there, since it's all fairly essential). The class file `diss.cls` should probably not be changed unless you know what you're doing, aside from:
- any line with `%FORMAT` in has some color/spacing option you're free to change;
- there are several AMS environments (listed at the end of [the above section](#provided-features)) defined, and you may add your own or change their names.



## Useful packages

Several of these will already be imported in this template, so most users will not strictly need this section; however, I still recommend taking a look. If at any point you feel you're missing some sort of functionality or symbol, this package list is a good place to check.

The boxes are checked based on whether or not the corresponding package is one included by default in this template.


### Macros for maths/science

- [x] `mathtools`: an essential package.

- [x] `amsmath`: an essential package (I believe `mathtools` includes this for you, but it doesn't hurt to include it yourself).

- [ ] `tensor`: useful for tensor notation (as the name suggests), but also more generally for any super-/sub-scripts on the *left* hand side of stuff.

- [ ] `cancel`: gives you visual strikethroughs (`\cancel`, `\cancelto`) to demonstrate cancellation of terms.

- [ ] `physics`: tons of macros for calculus and linear algebra. Note: $\LaTeX$'s usual "implicit arguments" (e.g., `\frac12` or `\sqrt x`) do not work in this package (by design, as many of the macros accept variable numbers of arguments)! Instead, every argument must be made explicit: `\dd{x}` for the "$\mathrm dx$" in integrals, `\dv{f}{x}` for the derivative of $f$ with respect to $x$, etc.. This package is not included by default, since it defines almost *too* large an amount of macros, to the point where it clashes with other essential packages (e.g. `siunitx`), so you're better off defining desired macros yourself, as I have done in `preamble.sty`. (The relevant macros are labelled with `%PHYSICS`, so you know what to delete in case you do want to use this package.)

- [x] `siunitx`: essential for trying to typeset scientific units of quantities.

- [ ] `mhchem`: essential for typesetting chemical formulae and reaction equations.

- [ ] `nicematrix`: essential if you want to do something complicated with a matrix (e.g. having strikethrough lines breaking it into blocks, or more generally adjusting the spacing and arrangement of elements).


### Symbols

- [x] `amssymb`: an essential package.

- [x] `stmaryrd`: several additional maths symbols, which are slightly less common but still do appear often.

- [ ] `mathabx`: if there's a maths symbol you need (that's not in one of these other packages), it will almost surely be here. (Beware, as this package is sort of cracking nuts with a sledgehammer; including this entire package will likely ruin your compilation times, and it will pollute the namespace, so you're better off manually pulling the individual symbol you need. See the definitions of `\nestedlt` and `\nestedgt` in `preamble.sty` if you want to do this. I imagine a similar method could be used for other large packages one wants to pick and choose individual symbols from, but I have never had a need to do this, so experiment at your own risk.)

- [ ] `pifont`: some generic symbols (useful in particular for check marks and cross marks).

- [ ] `wasysym`: some generic symbols (useful in particular for `\lightning`, commonly used as a contradiction symbol). Beware, since it overrides the usual integral signs; load it with `[nointegrals]` passed to ensure integrals remain as normal.

- [ ] `esint`: rare integral signs.


### Fonts

- [x] `amsfonts`: provides `\mathbb`, \mathfrak`, and `\mathcal`, for capital letters only.

- [x] `mathrsfs`: provides `\mathscr`, for capital letters only.

- [x] `bbm`: provides `\mathbbm`, the same as `\mathbb` except it also works for lowercase letters and for numbers.


### Figures / diagrams

- [ ] `float`: add more customisation for the layout of floats.

- [x] `caption`: essential for captioning figures.

- [ ] `subfig`: allows you to have multiple floats (images, diagrams, tables, etc) in the same figure.

- [ ] `subcaption`: goes with `subfig` to let you give your sub-figures each their own sub-caption.

- [x] `graphicx`: essential for embedding external raster images.

- [ ] `pdfpages`: essential for embedding external PDFs.

- [x] `svg`: essential for embedding external SVGs.

- [ ] `tikz`: used for creating your own diagrams with $\LaTeX$ code. TikZ is rather monumental, and it is not for the faint of heart, but it will give you beautiful diagrams in vector graphics, and with an impact on the filesize so small that it is just about negligible. It's bulky enough that it doesn't include the whole package automatically when you use it; instead, you must manually select the libraries you want using `\usetikzlibrary{}` (the argument should be a comma-separated list). Commonly needed libraries include `arrows`, `shapes`, `positioning`, and `intersections`.

- [ ] `tikz-cd`: a subpackage of `tikz` specialised for commutative diagrams. This one is much easier to get used to than main TikZ itself, and if you still can't stomach that it even has [a helpful visual editor online](https://q.uiver.app/).

- [ ] `pgfplots`: a subpackage of `tikz` specialised for creating plots. Often needed together with the TikZ library `intersections`.

- [ ] `csquotes`: essential for nice typesetting of block quotes.

- [x] `tabularx`: essential for tables.

- [ ] `array`: gives lots of easy small tweaks for tables.

- [ ] `booktabs`: lets you have elaborately customised/stylised tables.

- [ ] `listings`: essential for typesetting blocks of code.


### Layout / formatting

- [x] `geometry`: lets you specify page dimensions.

- [x] `titlesec`: gives you lots of formatting options for titles and headings.

- [x] `fancyhdr`: essential for non-trivial headers or footers.

- [x] `enumitem`: essential for bullet lists (`itemize`) and enumerated lists (`enumerate`).

- [x] `amsthm`: very basic theorem/definition/remark environments.

- [x] `tcolorbox`: gives highly customisable coloured boxes, which work great as an alternative to the usual `amsthm` environments (which, in my opinion, often don't stand out from the text very much, making these coloured boxes an easier-to-visually-parse alternative).

- [ ] `minipage`: as the name suggests, it allows you to effectively embed a small page of content within your page, as if you had made a separate PDF and inserted it as an image here. This is a very useful package for manually messing around with the position of things if you want multiple elements alongside each other.

- [ ] `wrapfig`: simple package for having text wrap around figures; it is very reliable in its designed use-cases, but trying to do anything fancy with it (e.g., put any floating environment inside the wrapped text itself) will cause errors (c.f. `wrapblock` below).

- [ ] `wrapblock`: very powerful new package for having text wrap around figures; it can support very fancy things (e.g., putting floating environments like `itemize` or `minipage` inside the wrapped text itself), but it is still a little rough around the edges and it might cause one or two minor technical bugs (c.f. `wrapfig` above). (For example, I have seen it curiously cause the text in the TikZ figure being wrapped around to go bold.) Since this is so new, it's not on Overleaf natively, so you need to download it yourself from [its CTAN page](https://ctan.org/pkg/wrapblock); download the `.zip` file and upload the `.sty` file from it here.

- [x] `microtype`: a package that makes tiny adjustments to lots of aspects of kerning to generally improve appearance. Formerly, the only reason not to include this was that it was slightly too pervasive, in that there were some situations it moved things around when that was undesirable (e.g. tables of contents, verbatim environments), but those have been fixed now. You might want to pass it the option `[stretch=10]`, since the default (20) can cause the occasional line to look blurred in some PDF readers if you're not zoomed in super far.

- [ ] `tabto`: lets you move text to a specific absolute indent within the page.


### Backmatter / bibliography

- [x] `tocbibind`: include a label for the bibliography (or tables of figures, etc) in the table of contents.

- [x] `biblatex`: essential for the bibliography.

- [ ] `appendix`: gives some commands to assist with making appendices. Here, I've opted for a home-brewed approach instead, since we only need to fit quite a constrained scope of usage, and since it means I can be 100% certain it works.

- [x] `hyperref`: gives you hyperlinks (both internal and external). Be warned, since the hoops this package has to jump through to get the $\LaTeX$ compiler to let you have hyperlinks within your document *will* tank your compile times and *will* cause certain other macros/packages to break in strange and confusing ways (e.g., it makes you have to use dodgy workarounds to get verbatim in footnotes or to get maths in headings); this package is completely essential, though, so one does simply have to deal with it.

- [x] `url`: useful for typesetting URLs outside the bibliography, or if URLs *in* the bibliography aren't appearing quite how you want them to (especially with respect to linebreaks at hyphens).


### Miscellaneous

- [x] `xcolor`: essential for good macro support of different colours.

- [ ] `cleveref`: helps internal hyperlinks to know what kind of thing they're referring to. The horrible methods needed to produce this can, and do, screw up certain other things in this template, so do not use this; instead, the command `\pref` that I've made here allows you to mostly achieve the same thing, and also have the text of the type of referenced environment be included as part of the clickable hyperlink (since by default only the number is clickable).

- [ ] `todonotes`: lets you mark areas you intend to come back to as an author/editor. (Of particular use is the fact that the macros aren't otherwise defined, so once you're done writing you can remove the package and then your document won't compile until all todo notes are resolved, which puts them vastly above simply putting comments.)

- [x] `accsupp`: accessibility support. It lets you give alt text for your maths and figures; even if you don't care about making it accessible, one cool thing this does is let you have the $\LaTeX$ code for a particular equation appear as the alt text of that equation, so (since alt text comes up when searching a PDF file) *you can make even the maths in your PDF searchable* by searching for the $\LaTeX$ code used to write the equation.

- [x] `etoolbox`/`expl3`/`xparse`: if you aren't familiar with the mess that is $\LaTeX3$, there are basically a whole bunch of desired $\LaTeX$ features that simply can't be implemented in a practical manner without breaking backwards compatibility or having to redesign the underlying engine. As such, the $\LaTeX3$ project as a whole was abandoned, and instead the core parts of it were broken down into individual packages, which (as a naming convention) generally start with `e`, or start or end with `x`. These are some of the main such packages, and they contain various code-side commands (as opposed to the front-end commands that you use to make stuff appear in your document) that $\LaTeX3$ would've added. If there's something complex you need to do on the actual code side of $\LaTeX$ (e.g., modifying the definition of an already-existing command), chances are that one of these will help you.
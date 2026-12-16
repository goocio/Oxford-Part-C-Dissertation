This is a template for Oxford Mathematics 4th year disserations. It is largely synthesised from my pre-existing [template for BSPs](https://github.com/goocio/BSP).



## Provided features



## Customisation



## Useful packages

(Several of these will already be imported in this template, so most users will not need this section; however, if you feel you're missing some sort of functionality or symbol, this package list is a good place to check.)


### Macros for maths/science

- `mathtools`: an essential package.

- `amsmath`: an essential package (I believe `mathtools` includes this for you, but it doesn't hurt to include it yourself).

- `tensor`: useful for tensor notation (as the name suggests), but also more generally for any super-/sub-scripts on the *left* hand side of stuff.

- `cancel`: gives you visual strikethroughs (`\cancel`, `\cancelto`) to demonstrate cancellation of terms.

- `physics`: tons of macros for calculus and linear algebra. Note: $\LaTeX$'s usual "implicit arguments" (e.g., `\frac12` or `\sqrt x`) do not work in this package (by design, as many of the macros accept variable numbers of arguments)! Instead, every argument must be made explicit: `\dd{x}` for the "$\mathrm dx$" in integrals, `\dv{f}{x}` for the derivative of $f$ with respect to $x$, etc..

- `siunitx`: essential for trying to typeset scientific units of quantities.

- `mhchem`: essential for typesetting chemical formulae and reaction equations.

- `nicematrix`: essential if you want to do something complicated with a matrix (e.g. having strikethrough lines breaking it into blocks, or more generally adjusting the spacing and arrangement of elements).


### Symbols

- `amssymb`: an essential package.

- `stmaryrd`: several additional maths symbols, which are slightly less common but still do appear often.

- `mathabx`: if there's a maths symbol you need (that's not in one of the aformentioned packages), it will almost surely be here. (Beware, as this package is sort of cracking nuts with a sledgehammer; including this entire package will likely ruin your compilation times, and it will pollute the namespace, so you're better off manually pulling the individual symbol you need. See the definitions of `\nestedlt` and `\nestedgt` in `preamble.sty` if you want to do this. I imagine a similar method could be used for other large packages one wants to pick and choose individual symbols from, but I have never had a need to do this, so experiment at your own risk.)

- `pifont`: some generic symbols (useful in particular for check marks and cross marks).

- `wasysym`: some generic symbols (useful in particular for `\lightning`, commonly used as a contradiction symbol). Beware, since it overrides the usual integral signs; load it with `[nointegrals]` passed to ensure integrals remain as normal.

- `esint`: rare integral signs.


### Fonts
- `amsfonts`: provides `\mathbb`, \mathfrak`, and `\mathcal`, for capital letters only.

- `mathrsfs`: provides `\mathscr`, for capital letters only.

- `mathbbm`: provides `\mathbbm`, the same as `\mathbb` except it also works for lowercase letters and for numbers.


### Figures / diagrams

- `float`: add more customisation for the layout of floats.

- `caption`: essential for captioning figures.

- `subfig`: allows you to have multiple floats (images, diagrams, tables, etc) in the same figure.

- `subcaption`: goes with `subfig` to let you give your sub-figures each their own sub-caption.

- `graphicx`: essential for embedding external images.

- `pdfpages`: essential for embedding external PDFs.

- `tikz`: used for creating your own diagrams with $\LaTeX$ code. TikZ is rather monumental, and it is not for the faint of heart, but it will give you beautiful diagrams in vector graphics, and with an impact on the filesize so small that it is just about negligible.

- `tikz-cd`: a subpackage of `tikz` specialised for commutative diagrams. This one is much easier to get used to than main TikZ itself, and if you still can't stomach that it even has [a helpful visual editor online](https://q.uiver.app/).

- `pgfplots`: a subpackage of `tikz` specialised for creating plots.

- `csquotes`: essential for nice typesetting of block quotes.

- `tabularx`: essential for tables.

- `array`: gives lots of easy small tweaks for tables.

- `booktabs`: lets you have elaborately customised/stylised tables.

- `listings`: essential for typesetting blocks of code.


### Layout / formatting

- `geometry`: lets you specify page dimensions.

- `titlesec`: gives you lots of formatting options for titles and headings.

- `fancyhdr`: essential for non-trivial headers or footers.

- `enumitem`: essential for bullet lists (`itemize`) and enumerated lists (`enumerate`).

- `amsthm`: very basic theorem/definition/remark environments.

- `tcolorbox`: gives highly customisable coloured boxes, which work great as an alternative to the usual `amsthm` environments (which, in my opinion, often don't stand out from the text very much, making these coloured boxes an easier-to-visually-parse alternative).

- `minipage`: as the name suggests, it allows you to effectively embed a small page of content within your page, as if you had made a separate PDF and inserted it as an image here. This is a very useful package for manually messing around with the position of things if you want multiple elements alongside each other.

- `wrapfig`: simple package for having text wrap around figures; it is very reliable in its designed use-cases, but trying to do anything fancy with it (e.g., put any floating environment inside the wrapped text itself) will cause errors (c.f. `wrapblock` below).

- `wrapblock`: very powerful new package for having text wrap around figures; it can support very fancy things (e.g., putting floating environments like `itemize` or `minipage` inside the wrapped text itself), but it is still a little rough around the edges and it might cause one or two minor technical bugs (c.f. `wrapfig` above). (For example, I have seen it curiously cause the text in the TikZ figure being wrapped around to go bold.)

- `microtype`: a package that makes tiny adjustments to lots of aspects of kerning to generally improve appearance. While one is almost always safe to simply use this package in every project, it can sometimes cause issues with the table of contents or with `\verbatim` (and its derivatives), so for safety it is not used by default in this template. Once your document is finished, try enabling this package, and if it doesn't cause issues, go for it. You might want to pass it the option `[stretch=10]`, since the default (20) can cause things to look blurred in some PDF readers if you're not zoomed in super far.

- `tabto`: lets you move text to a specific absolute indent within the page.


### Backmatter / bibliography

- `tocbibind`: include a label for the bibliography (or tables of figures, etc) in the table of contents.

- `biblatex`: essential for the bibliography.

- `appendix`: gives some commands to assist with making appendices. Here, I've opted for a home-brewed approach instead, since we only need to fit quite a constrained scope of usage, and since it means I can be 100% certain it works.

- `hyperref`: gives you hyperlinks (both internal and external). Be warned, since the hoops this package has to jump through to get the $\LaTeX$ compiler to let you have hyperlinks within your document *will* tank your compile times and *will* cause certain other macros/packages to break in strange and confusing ways (e.g., it makes you have to use dodgy workarounds to get verbatim in footnotes or to get maths in headings); this package is completely essential, though, so one does simply have to deal with it.

- `url`: useful for if URLs aren't appearing quite how you want them to.


### Miscellaneous

- `xcolor`: essential for good macro support of different colours.

- `cleveref`: helps internal hyperlinks to know what kind of thing they're referring to. The horrible methods needed to produce this can, and do, screw up certain other things in this template, so do not use this; instead, the command `\pref` that I've made here allows you to mostly achieve the same thing, and also have the text of the type of referenced environment be included as part of the clickable hyperlink (since by default only the number is clickable).

- `todonotes`: does what it says on the tin.

- `accsupp`: accessibility support. It lets you give alt text for your maths and figures; even if you don't care about making it accessible, one cool thing this does is let you have the $\LaTeX$ code for a particular equation appear as the alt text of that equation, so (since alt text comes up when searching a PDF file) *you can make even the maths in your PDF searchable* by searching for the $\LaTeX$ code used to write the equation.

- `etoolbox`/`expl3`/`xparse`: if you aren't familiar with the mess that is $\LaTeX3$, there are basically a whole bunch of desired $\LaTeX$ features that simply can't be implemented in a practical manner without breaking backwards compatibility or having to redesign the underlying engine. As such, the $\LaTeX3$ project as a whole was abandoned, and instead the core parts of it were broken down into individual packages, which (as a naming convention) generally start with `e`, or start or end with `x`. These are some of the main such packages, and they contain various code-side commands (as opposed to the front-end commands that you use to make stuff appear in your document) that $\LaTeX3$ would've added. If there's something complex you need to do on the actual code side of $\LaTeX$ (e.g., modifying the definition of an already-existing command), chances are that one of these will help you.
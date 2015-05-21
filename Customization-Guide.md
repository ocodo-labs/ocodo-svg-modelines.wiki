# Table of Contents

- [Simple Style overrides](#simple-style-overrides)
- [Creating your own theme](#creating-your-own-theme)
    - [Fix the package header](#fix-the-package-header)
    - [Theme Sections](#theme-sections)
        - [Theme](#theme)
        - [Styles](#styles)
        - [Rows](#rows)
        - [Widgets](#widgets) 
        - [Other info](#other-info)

## Simple Style overrides

If you want to change something, you can add a single style overrides to your `.emacs` / `.emacs.d/init.el`.

For example, override a specific style of a theme:

```
(defun ocodo-mesh-aqua-buffer-name-style (widget)
  (list :font-weight "normal"
        :font-size "8pt"
        :font-family "sans-serif"
        :fill (if (smt/window-active-p) "#FFFFFF" "#666666")))
```

Conditional settings can be used on any attribute.  

For example, as above, `:fill` is set when the window is active or not.

```
:fill (if (smt/window-active-p) "#FFFFFF" "#666666")
```

The `#FFFFFF` (white) is set when `smt/window-active-p` is **true** and `#666666` (mid-gray) is set when it's false.

Experiment with conditions as you see fit.

Any attribute available to a SVG [`tspan`][tspan] element is usable.

[![](custom-styles.gif)](custom-styles.gif)

## Creating your own theme

Of course, you can (and really I encourage you to do this!) completely modify a theme to suit your own tastes.

Simply copy a theme to a new filename, and update the occurrences of the theme's name and prefix. Emacs **iEdit** is perfect for this, (read all about [iEdit here][iedit-mastering-emacs])

[![](iedit-rename.gif)](iedit-rename.gif)

In the screencast above, I've copied `ocodo-geometry-flakes-smt.el` and then used `iedit-mode` to rename all the occurrences of the theme prefix: `ocodo-geometry-flakes` and changed it to `custom-flakes-theme`

You can easily use `M-< M-x query-replace` (or `M-< M-%`) to do the replace instead.

### Fix the package header

Even if you don't want to release the theme to other people, you should update the package header to make life easier for yourself when you want to install it in your own Emacs.

[![](set-header-info.gif)](set-header-info.gif)

You can change the author to yourself (don't worry about adding email if you don't want to), and the version can be reset to _0.1.0_

You must add a dependency on `ocodo-svg-modelines`. To do this, change the current `Package-Requires:` entry to:

```lisp
Package-Requires: ((svg-mode-line-themes "0") (ocodo-svg-modelines "0"))
```

Your **Commentary:** box can contain whatever you like.  

Including a note in your `Commentary:` that your theme is extended from (or otherwise built with the help of) `ocodo-svg-modelines`,  will help others find it and create their own themes.  I'd like that.

### Theme Sections

#### Theme

The main theme section is a collection of widgets (explained below) with styles applied to them, and rows.



#### Styles

Styles are attribute lists, which allow you to apply font and color changes to a widget. We can also do some useful things with emacs lisp to make them change when different conditions apply.

Here's a very simple style:

```
(defun my-theme-flakes-buffer-name-style (widget)
  (list :font-weight "normal"
        :font-size "8pt"
        :font-family "sans-serif"
        :fill (if (smt/window-active-p) "#FFFFFF" "#666666")))
```

`:font-weight` - is the equivalent of the [font-weight SVG style][font-weight].  It's used to set the boldness or lightness of the text.

`:font-size` - is fairly obvious, it's used to set the size of the font. You can use any valid [SVG font-size value][font-size].

`:font-family` - the font to use to render the text using this style.  Any font available on your system, should work, however, if you plan to share your theme, take care to either use globally available fonts, or supply fonts you want to use with your theme. (or explain how to get them.)  This attribute is the equivalent of [SVG font-family][font-family].

`:fill` - for styles, [`fill`][fill] is the fill color of text to use, [`stroke-color`][stroke-color] is also available for you to experiment with.

In the example above, we set the `fill` color conditionally, depending on the state of the current modeline window.  If it's active we set it to white (`#FFFFFF`) if it's inactive, we set it to mid-gray (`#666666`).  You should experiment with conditions as you see fit.  In a moment I'll explain a slightly more complex condition.

Remember any attribute available to a SVG [`tspan`][tspan] element is usable.

The following example is using a slightly more complex condition.  This style is used to show if the file is saved or not.  It also needs to change for both saved or unsaved, if the modeline is in an active window or not.

We'll use a red color to indicate if the buffer is changed and saveable.  Light red for an active buffer and dark red for an inactive one.

For buffers that aren't changed, we use a green color. A brighter green color for an active buffer and a darker green for an inactive one.

Let's look at the code.

```
(defun my-theme-flakes-dirty-style (widget)
  (list :font-weight "normal"
        :font-size "11pt"
        :font-family "sans-serif"
        :fill (if (and 

                  ;; If our current buffer has a file name or can be saved...
                  (or buffer-file-name buffer-offer-save)

                  ;; and the buffer is changed or modified in some way
                  (buffer-modified-p))

            ;; We say that it's dirty...                  

                  (if (and (smt/window-active-p) buffer-file-name) ;; so if the window is active...
                      "#FF6060" ;; set the color to a light red.
                      "#763030") ;; but if it's inactive we set the color to a darker red. 

            ;; Otherwise we say it's clean or untouched...

                (if (smt/window-active-p) ;; so if the window is active...
                    "#1F4F25" ;; set the color to a light green
                    "#143519")))) ;; but if it's inactive we set the color to a darker green. 

```

#### Rows

TODO

#### Widgets 

TODO

#### Other info

[iedit-mastering-emacs]: https://www.masteringemacs.org/article/iedit-interactive-multi-occurrence-editing-in-your-buffer

[tspan]: https://developer.mozilla.org/en-US/docs/Web/SVG/Element/tspan
[text]: https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text

[font-weight]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/font-weight
[font-size]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/font-size
[font-family]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/font-size
[fill]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill
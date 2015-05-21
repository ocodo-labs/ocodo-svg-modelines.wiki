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
        :font-size "8pt" ;; Change font size to whatever you'd like.
        :font-family "sans-serif" ;; or the Font Face
        :fill (if (smt/window-active-p) "#FFFFFF" "#666666")))
        ;; the (if) sets the active text color to white and inactive to mid-dark-grey
```

Conditional settings can be used on any attribute.  In the style definition above, `:fill` is different when the window is active or not.  We could set the `:font-size` relative to the emacs default size, if it changed, or perhaps if the text scale had changed. (I chose not to do this with my themes, but hey, go nuts!)

Any attribute available to a SVG [`tspan`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/tspan) element is usable.

[![](custom-styles.gif)](custom-styles.gif)

## Creating your own theme

Of course, you can (and really I encourage you to do this!) completely modify a theme to suit your own tastes.

Simply copy a theme to a new filename, and update the occurrences of the theme's name and prefix. Emacs **iEdit** is perfect for this, (read all about [iEdit here](https://www.masteringemacs.org/article/iedit-interactive-multi-occurrence-editing-in-your-buffer))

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

Including a note in your `Commentary:` that your theme is extended from (or otherwise built with the help of) the `ocodo-svg-modelines`,  will help others find it and create their own themes.  I'd like that.

### Theme Sections

#### Theme

TODO

#### Styles

TODO

#### Rows

TODO

#### Widgets 

TODO

#### Other info
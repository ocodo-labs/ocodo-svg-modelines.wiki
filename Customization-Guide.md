# Table of Contents

- [Simple Style overrides](#simple-style-overrides)
- [Creating your own theme](#creating-your-own-theme)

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

Like this ...

[![](iedit-rename.gif)](iedit-rename.gif)

Then update the header info...

[![](set-header-info.gif)](set-header-info.gif)

You can change the author to yourself (don't worry about adding email if you don't want to), and the version can be reset to _0.1.0_

You must add a dependency on `ocodo-svg-modelines`. To do this, change the current `Package-Requires:` entry to:

```lisp
Package-Requires: ((svg-mode-line-themes "0") (ocodo-svg-modelines "0"))
```

For GNU/GPL License purposes, you must also add a note to the commentary, saying your theme extends from _ocodo-svg-modelines_.

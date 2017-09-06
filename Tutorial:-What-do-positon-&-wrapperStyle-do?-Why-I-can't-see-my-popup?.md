It happens that you add a popup but can't see it.
It's not good though.
But please take patient and follow this guide.

Each layer of popup contains two children: fullscreen mask (optional) and an animated wrapper.
Your popup component is in the animated wrapper.

However, in this structure, if we don't specify the (popup) component's size info, the wrapper may occupy zero zoom.

In this case, we suggest two ways to specify the size info:
- Specify the width in the component (like Toast Demo).
- Specify position style for the wrapper (like ActionSheet Demo).

The `position` is just a shorthand. e.g. `position: 'bottom'` is equal to `position: 'absolute', left: 0, right: 0, bottom: 0` in `wrapperStyle`, which means 100% width in the bottom of screen.
For full definition, please view `lib/util/createWrapperStyle.js`

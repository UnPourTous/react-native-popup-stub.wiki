## [English Version](#en)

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

## [中文版](#cn)

有时候，你会发现添加了一个popup，但是页面上看不到。
这不符合直觉，但不要着急，请参考以下方法。

每一个popup层，都是全屏的，它包含两个子元素：一个全屏蒙层（可选）和一个动画容器。
你的自定义popup（比如Toast，为免混淆，以下称component）就在那个动画容器里。

然而在这种结构下，如果不指定component的尺寸，则动画容器可能不可见。

具体原因暂不详述，但这里给出两种解决方案：

- 指定component的宽度，例如Demo中的Toast实现。
- 指定动画容器的尺寸（绝对定位或宽度），例如Demo中的ActionSheet实现。

`wrapperStyle`对应动画容器的样式，而`position`选项是对绝对定位方式的一种预定义。
比如，`position: 'bottom'`等价于`position: 'absolute', left: 0, right: 0, bottom: 0`，意思是component居于屏幕底部，占100%宽度，高度自适应。
具体的实现，请查看文件`lib/util/createWrapperStyle.js`。
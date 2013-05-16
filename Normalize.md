normalize 的目的是处理浏览器默认样式的细微差异，使其尽量贴近 HTML 规范推荐的默认样式，提供一些最基本的可读性保障。开发者在基于此开发更高层的样式时，可以更少地去考虑对浏览器默认样式差异的处理。

关于 normalize vs. reset 的话题，可以参考 normalize.css 的[介绍文档](http://nicolasgallagher.com/about-normalize-css/)。

下面是一些和样式归一化相关的一些资料：

### HTML 规范推荐默认样式
* [Default style sheet for HTML 4](http://www.w3.org/TR/CSS21/sample.html)
* [HTML suggested default rendering for CSS UA](http://www.w3.org/html/wg/drafts/html/CR/rendering.html)

### 浏览器默认样式
* [Internet Explorer User Agent Style Sheets](http://www.iecss.com/)
* Firefox 默认样式：（用 Firefox 打开）
    * `resource://gre-resources/html.css`
    * `resource://gre-resources/ua.css`
    * `resource://gre-resources/forms.css`
* [WebKit 默认样式](http://trac.webkit.org/browser/trunk/Source/WebCore/css/html.css)

### 其它资料
* [normalize.css](http://necolas.github.io/normalize.css/)（2.x 版本相比 1.x 版本去除了对过时浏览器的支持）
* YUI CSS [reset](http://yui.yahooapis.com/3.10.1/build/cssreset/cssreset.css) & [base](http://yui.yahooapis.com/3.10.1/build/cssbase/cssbase.css)
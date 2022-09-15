Welcome to the cnblogs-theme-blogure wiki!

## Objects

<dl>
<dt><a href="#global">global</a> : <code>object</code></dt>
<dd><p>全局</p>
</dd>
<dt><a href="#header">header</a> : <code>object</code></dt>
<dd><p>博客标题导航等</p>
</dd>
<dt><a href="#main">main</a> : <code>object</code></dt>
<dd><p>主体content, 目前用于承载{MainPosts,Page} {MainPost}</p>
</dd>
<dt><a href="#post">post</a> : <code>object</code></dt>
<dd><p>随笔[文章]</p>
</dd>
<dt><a href="#posts">posts</a> : <code>object</code></dt>
<dd><p>随笔[文章]列表</p>
</dd>
</dl>
<span class="more"></span>
<a name="global"></a>

## global : <code>object</code>
全局

**Kind**: global namespace  

* [global](#global) : <code>object</code>
    * [.reset()](#global.reset)
    * [.initDataTheme()](#global.initDataTheme)
    * [.petitevueOnload(dom)](#global.petitevueOnload)
    * [.highlightNumber(dom)](#global.highlightNumber)
    * [.darkSwitcherWithStorage(dom)](#global.darkSwitcherWithStorage)
    * [.darkSwitcher(dom)](#global.darkSwitcher)
    * [.Get(url)](#global.Get)
    * [.markdown_highlight_swap()](#global.markdown_highlight_swap)
    * [.stub()](#global.stub)

<a name="global.reset"></a>

### global.reset()
IIFE

**Kind**: static method of [<code>global</code>](#global)  
**See**: markdown_highlight_swap  
<a name="global.initDataTheme"></a>

### global.initDataTheme()
读取WindowLocalStorage中设置的亮色暗色状态 IIFE

**Kind**: static method of [<code>global</code>](#global)  
<a name="global.petitevueOnload"></a>

### global.petitevueOnload(dom)
onload触发设置body可见, 触发各个组件的数据加载, 挂载dom

**Kind**: static method of [<code>global</code>](#global)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="global.highlightNumber"></a>

### global.highlightNumber(dom)
代码行号显示 兼容博客园自身配置

**Kind**: static method of [<code>global</code>](#global)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="global.darkSwitcherWithStorage"></a>

### global.darkSwitcherWithStorage(dom)
更改的亮色暗色状态并存储到WindowLocalStorage

**Kind**: static method of [<code>global</code>](#global)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="global.darkSwitcher"></a>

### global.darkSwitcher(dom)
点击触发亮色暗色切换

**Kind**: static method of [<code>global</code>](#global)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="global.Get"></a>

### global.Get(url)
原生xhr

**Kind**: static method of [<code>global</code>](#global)  

| Param | Type |
| --- | --- |
| url | <code>String</code> | 

<a name="global.markdown_highlight_swap"></a>

### global.markdown\_highlight\_swap()
markdown_highlight 是异步的, 而且没有给到应用. 使用 patch 来主动管控 markdown_highlight.

**Kind**: static method of [<code>global</code>](#global)  
<a name="global.stub"></a>

### global.stub()
IIFE

**Kind**: static method of [<code>global</code>](#global)  
**See**: markdown_highlight_swap  
<a name="header"></a>

## header : <code>object</code>
博客标题导航等

**Kind**: global namespace  
<a name="header.GetHeader"></a>

### header.GetHeader(originBody)
header数据加载

**Kind**: static method of [<code>header</code>](#header)  

| Param | Type |
| --- | --- |
| originBody | <code>Element</code> | 

<a name="main"></a>

## main : <code>object</code>
主体content, 目前用于承载{MainPosts,Page} {MainPost}

**Kind**: global namespace  
<a name="main.GetMain"></a>

### main.GetMain(originBody)
main数据加载

**Kind**: static method of [<code>main</code>](#main)  

| Param | Type |
| --- | --- |
| originBody | <code>Element</code> | 

<a name="post"></a>

## post : <code>object</code>
随笔[文章]

**Kind**: global namespace  

* [post](#post) : <code>object</code>
    * [.tocbotOnload(dom)](#post.tocbotOnload)
    * [.tocSwitcher(dom)](#post.tocSwitcher)
    * [.MainPost(detaildom)](#post.MainPost)

<a name="post.tocbotOnload"></a>

### post.tocbotOnload(dom)
onload触发渲染目录

**Kind**: static method of [<code>post</code>](#post)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="post.tocSwitcher"></a>

### post.tocSwitcher(dom)
点击触发显示目录

**Kind**: static method of [<code>post</code>](#post)  

| Param | Type |
| --- | --- |
| dom | <code>Element</code> | 

<a name="post.MainPost"></a>

### post.MainPost(detaildom)
post数据加载

**Kind**: static method of [<code>post</code>](#post)  

| Param | Type |
| --- | --- |
| detaildom | <code>Element</code> | 

<a name="posts"></a>

## posts : <code>object</code>
随笔[文章]列表

**Kind**: global namespace  

* [posts](#posts) : <code>object</code>
    * [.MainPosts(postlistdoms, descsdoms, pagedoms)](#posts.MainPosts)
    * [.MainPage(originBody)](#posts.MainPage)

<a name="posts.MainPosts"></a>

### posts.MainPosts(postlistdoms, descsdoms, pagedoms)
posts数据加载

**Kind**: static method of [<code>posts</code>](#posts)  

| Param | Type |
| --- | --- |
| postlistdoms | <code>Element</code> | 
| descsdoms | <code>Element</code> | 
| pagedoms | <code>Element</code> | 

<a name="posts.MainPage"></a>

### posts.MainPage(originBody)
page数据加载

**Kind**: static method of [<code>posts</code>](#posts)  

| Param | Type |
| --- | --- |
| originBody | <code>Element</code> | 

原因
---

allone是通过seajs框架的require来进行css的加载。而require是异步加载，因为延时的存在，所以在页面展示上似乎是一个从没有样式到闪一下，样式正常。

解决
---
在&lt;head&gt;中表示，该页面使用了bootstrap，这样会直接同步的加载bootstrap对应的css(目前还有chosen、zTree可以通过这中方法来搞定)

    <script type="text/javascript">
        seajs.use(['bootstrap'], function () {})
    </script>

在项目中如果css需要预先加载，那么还是传统的通过link标签加入页面中吧



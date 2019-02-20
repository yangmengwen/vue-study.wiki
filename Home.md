Welcome to the vue-study wiki!
###### 修饰符总结
>> v-on:click.prevent.self会阻止所有的点击事件
>> v-on:click.self.prevent只会阻止当前元素自身的点击事件
###### 新增的passive修饰符有利于移动端的性能提升
> v-bind:scroll.passive 会在滚动事件未执行完成时就触发，也就是页面滚动就会触发，防止页面滚动出现延迟的问题
> v-model.lazy 懒加载等待事件触发完成之后加载
> v-on:click.native 监听原生事件
###### v-if和v-show的区别
1. 两者都是判断dom是否显示
2. v-if是根据判断条件判断删除或重建dom节点
3. v-show始终存在dom节点中，只是修改元素的样式控制显示隐藏
4. v-if不适合频繁的切换，容易消耗性能，v-show适合
 
###### v-if和v-show导致的闪烁如何解决
> 可在根元素上设置v-cloak
```
<html>
<!--在这里插入内容-->
    <style>
        [v-cloak]  {
            display: none;
        }
    </style>
    <div id='app' v-cloak> 
    <div v-if="isShow"></div>
    </div><
</html>
```
###### 子组件获取不到父组件传值问题
> 由于父组件异步加载数据导致在页面渲染子组件的时候拿不到值
```
    解决：
        在子组件内部监听父组件传过来的值
```
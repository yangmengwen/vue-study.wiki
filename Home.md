Welcome to the vue-study wiki!
###### 生命周期
> vue共有8个生命周期
1. beforeCreat()/created(),在beforeCreat创建前阶段vue实例$el和数据对象data都是undefined;在created()创建后阶段vue实例已经初始化，但实例为挂载，获取不到$el,数据对象可获取
2. beforeMount()/mounted(),beforeMount加载前阶段vue实例完成初始化，但实例挂载到虚拟的Dom节点上，此时Dom元素没有渲染完成；mounted阶段vue实例挂载完成，Dom渲染完成
3. beforeUpdate()/updated(),当data对象中的数据发生变化时会触发这两个阶段
4. beforeDestroy()/destoryed(),在此阶段data数据的变化不会触发其变化，destoryed阶段实例的绑定和监听事件都会解除，但是Dom结构依然存在
###### vue-router导航钩子
1. 全局导航钩子 beforeEach(to,from,next){}
2. 单个导航钩子
`
var routes= [{
    name: 'login',
    path: '/login',
    components: 'foo',
    meta: {
        headerTitle: 'login'
    }
}]
`
3. 组件内的钩子 beforeRouteEnter(to,from,next){}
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
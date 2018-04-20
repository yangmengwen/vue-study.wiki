Welcome to the vue-study wiki!
## 修饰符总结
>> v-on:click.prevent.self会阻止所有的点击事件
>> v-on:click.self.prevent只会阻止当前元素自身的点击事件
#### 新增的passive修饰符有利于移动端的性能提升
>> v-bind:scroll.passive 会在滚动事件未执行完成时就触发，也就是页面滚动就会触发，防止页面滚动出现延迟的问题
>> v-model.lazy 懒加载等待事件触发完成之后加载
>> v-on:click.native 监听原生事件
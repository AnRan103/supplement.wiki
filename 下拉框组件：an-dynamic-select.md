## an-dynamic-select

![image](https://note.youdao.com/yws/public/resource/42ce1e548fbbf734a9ebb86b1e95e2e1/xmlnote/24A879825DE64D09ADB9AF2387FFFE65/3011)

#### example

```
<template>
  <div>
    <an-dynamic-select
      v-model="selectValue" 
      :remote-method="getSelectData"
      :map="{label: 'name', value: 'id'}"
      :optionDisabled="(item) => item.disabled"
      @change="handleChange"
      style="width: 200px;"></an-dynamic-select>
  </div>
</template>
<script>
export default {
  data() {
    return {
      selectValue: '',
    };
  },
  methods: {
    getSelectData(params, cb) {
      // params，Object，包括以下字段
      // value: '用户输入的，根据这个字段搜索'
      // pageNo: 要请求的页码
      // pageSize: 一页多少条数据
      console.log('getSelectData', params);
      
      // 请求服务端获取数据
      const list = new Array(10).fill(1).map((item) => {
        const id = parseInt(Math.random() * 1000);
        return {
          id,
          name: `example${id}`,
        };
      });
      setTimeout(() => {
        // 请求完成后，调用cb，结构如下
        cb({
          pageNo: params.pageNo + 1,
          pageSize: 10,
          totalPage: 10, // 总页数
          list,
        })
      }, 1000);
    },
  },
};
</script>
<style lang="less" scoped>

</style>

```
* props
  * v-model，String
  * remote-method, Function, 动态获取数据的函数，两个参数，具体使用详见示例代码
  * map, Object, label代表显示的字段名，value表示唯一性字段名
  * optionDisabled, Function, 返回当前项是否禁用的函数，参数为当前项的数据
* event
  * change, select的change事件
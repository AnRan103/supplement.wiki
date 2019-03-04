## an-calendar

![image](https://note.youdao.com/yws/public/resource/42ce1e548fbbf734a9ebb86b1e95e2e1/xmlnote/28DE5E18894B445BA4535B434D06D0CF/3000)

#### example

```
<template>
  <div>
    <an-calendar
      v-model="date"
      :tooltip="true"
      :data="dateInfo"
      :month-range="[0,Infinity]"
      :disabledDate="disabledDate"
      @change="handleDayChange"
      @month-change="handleMonthChange"
      style="width: 700px;"></an-calendar>
  </div>
</template>
<script>
export default {
  data() {
    return {
      date: null,
      dateInfo: {
        num: {
          20190306: 4,
          20190316: 1,
          20190416: 1,
          20190507: 1,
        },
        info: {},
      },
    };
  },
  methods: {
    dateChange(value) {
      console.log(value);
    },
    disabledDate(day) {
      // { date: 22, month: 2, notCurrent: false, value: "2019-03-22", year: 2019 }
      return new Date() > new Date(day.value);
    },
    handleDayChange(day) {
      console.log('handleDayChange', day);
    },
    handleMonthChange(month) {
      console.log('handleMonthChange', month);
    },
  },
};
</script>

```


* props
  * value，String，v-model传入的值，格式：2018-4-18
  * monthRange, Array, 月份可以切换的范围，默认没有限制，例如，[4, 6]表示可以向前切换4个月，向后切换6个月
  * disabledDate, Function, 判断当前日期是否禁用的函数，默认不禁用，true禁用，false不禁用
  * tooltip, Boolean, 是否有鼠标移入效果，默认false
  * data, Object, {num: {}, info: {}}，
    * num,Object，某天的随访计划数量，{'20180507': 4}
    * info,Object，某天的随访计划数据,{'20180507': [{},{}]}

* event
  * change，选中某个日期时触发
  * month-change, 月份切换时触发，参数：[本月第一天，本月最后一天]



## an-text-input 

![image](https://note.youdao.com/yws/public/resource/42ce1e548fbbf734a9ebb86b1e95e2e1/xmlnote/8FD5A27C7E72485CB6E2EFD795338DD0/3009)

#### example

```
<template>
  <div>
    <an-text-input 
      v-model="value" 
      :maxlength="12" 
      :disabled="false"
      :required="false"
      style="width: 200px;"></an-text-input>
  </div>
</template>
<script>
export default {
  data() {
    return {
      value: '文本文本',
    };
  },
};
</script>

```
* props
  * v-model，String，初始值
  * maxlength, Number，文本长度限制
  * disabled, Boolean, 是否显示编辑按钮
  * required, Boolean, 是否允许为空



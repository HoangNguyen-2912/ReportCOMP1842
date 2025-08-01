<template>
    <div>
      <h1>Show Word</h1>
  
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="germany flag"></i> German
        </div>
        <input type="text" readonly  :value="word.german"/>
      </div>
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="united kingdom flag"></i> English
        </div>
        <input type="text" readonly  :value="word.english"/>
      </div>
      <div class="ui labeled input fluid">
        <div class="ui label">
          <i class="vietnamese flag"></i> Vietnamese
        </div>
        <input type="text" readonly  :value="word.vietnamese"/>
      </div>
      <div class="action" @click-prevent="onEdit(word._id)">
        <a :href="`/words/${word._id}/edit`">
            <button class="ui yellow button">✏️ Edit</button>
          </a>
      </div>
    </div>
  </template>
  
  <script>
  import { api } from '../helpers/helpers';

  export default {
    name: 'show',
    data() {
      return {
        word: ''
      };
    },
    async mounted() {
      this.word = await api.getWord(this.$route.params.id);
    }
  };
  </script>
  
  <style scoped>
  .actions a {
    display: block;
    text-decoration: underline;
    margin: 20px 10px;
  }
  </style>
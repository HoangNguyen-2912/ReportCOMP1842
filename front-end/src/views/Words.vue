<template>
  <div>
    <h1 style="color: white;">Words</h1>
    <table id="words" class="ui celled compact table">
      <thead>
        <tr>
          <th style="text-align: center;"><i>English</i></th>
          <th style="text-align: center;"><i>German</i></th>
          <th style="text-align: center;"><i>Vietnamese</i></th>
          <th colspan="4" style="text-align: center;"><i>Action</i></th>
        </tr>
      </thead>
      <tr v-for="(word, i) in words" :key="i">
        <td>{{ word.english }}</td>
        <td>{{ word.german }}</td>
        <td>{{ word.vietnamese }}</td>
        <td width="75" class="center aligned" @click-prevent="onShow(word._id)">
          <a :href="`/words/${word._id}`">
            <button class="ui blue button">👀 Show</button>
          </a>
        </td>
        <td width="75" class="center aligned" @click-prevent="onEdit(word._id)">
          <a :href="`/words/${word._id}/edit`">
            <button class="ui yellow button">✏️ Edit</button>
          </a>
        </td>
        <td width="75" class="center aligned">
            <button @click="onDestroy(word._id)" class="ui red button">🗑️ Delete</button>
        </td>
      </tr>
    </table>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';

export default {
  name: 'words',
  data() {
    return {
      words: []
    };
  },
 methods: {
  async onDestroy(id) {
    const sure = window.confirm('Are you sure?');
    if (!sure) return;

    await api.deleteWord(id);
    this.flash('Word deleted successfully!', 'success');
    this.words = this.words.filter(word => word._id !== id);
  }
},
  async mounted() {
    this.words = await api.getWords();
  }
};
</script>


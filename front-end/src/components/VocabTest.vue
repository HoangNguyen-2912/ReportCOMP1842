<template>
  <div>
    <h1 class="ui header" style="color: white;">Vocabulary Test</h1>

    <div v-if="words.length === 0">
      <p>Loading words...</p>
    </div>

    <div v-else>
      <div v-for="(word, index) in words" :key="index" class="test-item">
        <p style="color: red;"><strong style="color: white">German:</strong> {{ word.german }} </p>

        <input
          v-model="userAnswers[index].english"
          placeholder="Translate to English"
          :class="{
            correct: results[index]?.english,
            wrong: results[index] && results[index].english === false
          }"
          class="ui input"
        />

        <input
          v-model="userAnswers[index].vietnamese"
          placeholder="Translate to Vietnamese"
          :class="{
            correct: results[index]?.vietnamese,
            wrong: results[index] && results[index].vietnamese === false
          }"
          class="ui input"
        />
      </div>

      <button class="ui primary button" @click="submitTest">Submit</button>

      <div v-if="score !== null" class="result">
        <h2 class="ui header" style="color: white;">Your Score: {{ score }}/{{ words.length * 2 }}</h2>
        <p class="feedback" :class="feedbackClass">{{ feedbackMessage }}</p>
      </div>
    </div>
  </div>
</template>

<script>
import { api } from '../helpers/helpers';

export default {
  name: 'VocabTest',
  data() {
    return {
      words: [],
      userAnswers: [],
      results: [],
      score: null,
      feedbackMessage: '',
      feedbackClass: ''
    };
  },
  mounted() {
    console.log("✅ VocabTest component đã mounted");
    this.fetchWords();
  },
  methods: {
    async fetchWords() {
      try {
        const res = await api.getWords();
        this.words = this.shuffle(res).slice(0, 5);
        this.userAnswers = this.words.map(() => ({
          english: '',
          vietnamese: ''
        }));
        this.results = this.words.map(() => ({
          english: null,
          vietnamese: null
        }));
      } catch (err) {
        console.error("❌ Error:", err);
      }
    },
    shuffle(array) {
      return array.sort(() => 0.5 - Math.random());
    },
    submitTest() {
      console.log("🧪 Submitted");
      let total = 0;
      this.results = this.words.map((word, i) => {
        const answer = this.userAnswers[i];
        const res = { english: false, vietnamese: false };

        if (answer.english.trim().toLowerCase() === word.english.toLowerCase()) {
          res.english = true;
          total++;
        }

        if (answer.vietnamese.trim().toLowerCase() === word.vietnamese.toLowerCase()) {
          res.vietnamese = true;
          total++;
        }

        return res;
      });

      this.score = total;
      const max = this.words.length * 2;

      if (total === max) {
        this.feedbackMessage = "🎉 Amazing !";
        this.feedbackClass = "perfect";
      } else if (total >= max * 0.5) {
        this.feedbackMessage = "👍 Good Job !";
        this.feedbackClass = "good";
      } else {
        this.feedbackMessage = "😢 Try Better Next Time !";
        this.feedbackClass = "bad";
      }

      setTimeout(() => {
        this.$router.push('/words');
      }, 2000);
    }
  }
};
</script>

<style scoped>
.correct {
  border: 2px solid green;
}
.wrong {
  border: 2px solid red;
}
input {
  margin-bottom: 10px;
  padding: 8px;
  width: 300px;
}
button {
  margin-top: 15px;
}
.result {
  margin-top: 20px;
}
.feedback {
  font-weight: bold;
}
.feedback.perfect {
  color: green;
}
.feedback.good {
  color: orange;
}
.feedback.bad {
  color: red;
}
</style>

<template>
  <div>
    <h2>Simple Submit Test</h2>

    <input v-model="text" placeholder="Type something..." />
    <button @click="handleSubmit">Submit</button>

    <p v-if="submitted">✅ You submitted: {{ text }}</p>
  </div>
</template>

<script>
export default {
  name: "TestSubmit",
  data() {
    return {
      text: '',
      submitted: false
    };
  },
  methods: {
    handleSubmit() {
      console.log("✅ Button clicked with:", this.text);
      this.submitted = true;
    }
  }
};
</script>

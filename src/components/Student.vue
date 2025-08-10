<template>
  <div
    style="height: 300px; width: 100%; background-color: #b672ff"
    class="mt-5"
  >
    <h1
      class="text-center pt-5 text-white"
      style="font-weight: 700; font-size: 34px"
    >
      Student's Testimonials
    </h1>
    <p class="text-white text-center">
      Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet velit.<br />
      Aliquam vulputate velit imperdiet dolor tempor tristique.
    </p>
    <v-row>
      <v-col cols="4" v-for="(info, i) in infos" :key="i">
        <v-card class="mx-4 mt-8" :subtitle="info.sub" :title="info.title">
          <template v-slot:prepend>
            <v-avatar size="40" variant="outlined">
              <v-img alt="John" :src="info.img"></v-img>
            </v-avatar>
          </template>

          <v-card-text
            >Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do
            eiusmod.</v-card-text
          >
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>
<script>
export default {
  data: () => ({
    loading: false,
    selection: 1,
    infos: [
      { img: "u1.jpg", title: "Alexa", sub: "Artificial Intejegent" },
      { img: "u2.jpg", title: "Emily", sub: "Artificial Intejegent" },
      { img: "u3.jpg", title: "James", sub: "Artificial Intejegent" },
    ],
  }),

  methods: {
    reserve() {
      this.loading = true;

      setTimeout(() => (this.loading = false), 2000);
    },
  },
};
</script>

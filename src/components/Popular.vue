<template>
  <div
    style="height: 550px; width: 100%; background-color: #b672ff"
    class="mt-5"
  >
    <h1
      class="text-center pt-5 text-white"
      style="font-weight: 700; font-size: 34px"
    >
      Our Popular courses
    </h1>
    <p class="text-white text-center">
      Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet velit.<br />
      Aliquam vulputate velit imperdiet dolor tempor tristique.
    </p>
    <v-row>
      <v-col cols="4" v-for="(info, i) in infos" :key="i">
        <v-card class="mx-4 mt-4" max-width="">
          <template v-slot:loader="{ isActive }">
            <v-progress-linear
              :active="isActive"
              color="deep-purple"
              height="4"
              indeterminate
            ></v-progress-linear>
          </template>

          <v-img height="200" :src="info.img" cover class="ma-2"></v-img>

          <v-card-item class="mt-n6">
            <v-toolbar color="transparent">
              <v-btn
                class="text-none"
                color="#CD7BDF"
                variant="tonal"
                prepend-icon="mdi mdi-circle-medium"
              >
                {{ info.bt1 }}
              </v-btn>
              <v-spacer></v-spacer>
              <v-btn
                class="text-none"
                color="#CD7BDF"
                variant="flat"
                prepend-icon="mdi mdi-star"
              >
                {{ info.bt2 }}
              </v-btn>
            </v-toolbar>

            <v-card-title>{{ info.title }}</v-card-title>

            <v-card-subtitle>
              <v-icon
                color="#CD7BDF"
                icon="mdi mdi-book-open-blank-variant"
                size="small"
              ></v-icon>
              <span class="ml-2">{{ info.book }}</span>
              <v-icon
                color="#CD7BDF"
                icon="mdi mdi-account"
                size="small"
              ></v-icon>
              <span class="ml-2">{{ info.student }}</span>
            </v-card-subtitle>
          </v-card-item>
          <v-divider class="mx-4 mb-1"></v-divider>
          <v-card-actions>
            <span>{{ info.money }}</span>
            <v-spacer></v-spacer>
            <v-avatar>
              <v-img
                alt="John"
                src="https://cdn.vuetifyjs.com/images/john.jpg"
              ></v-img>
            </v-avatar>
            <span>{{ info.fullname }}</span>
          </v-card-actions>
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
      {
        img: "1.jpg",
        bt1: "Web Design",
        bt2: "4.9",
        title: "Web Design & Developement",
        book: "27 Classes",
        student: "400 students",
        money: "$ 560",
        fullname: "J.Morgan",
      },
      {
        img: "1.avif",
        bt1: "UI/UX Design",
        bt2: "5.0",
        title: "Wireframing & Prototyping",
        book: "8 Classes",
        student: "173 students",
        money: "$ 160",
        fullname: "Jordan Re",
      },
      {
        img: "2.jpeg",
        bt1: "Data Seince",
        bt2: "4.8",
        title: "Python for Data seince",
        book: "14 Classes",
        student: "142 students",
        money: "$ 432",
        fullname: "Alex Taylor",
      },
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

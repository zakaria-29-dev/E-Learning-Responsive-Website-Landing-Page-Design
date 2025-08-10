<template>
  <div style="height: 520px; width: 100%">
    <v-app-bar color="#FAF4FB" class="px-16" flat>
      <v-app-bar-title style="font-weight: 700; font-size: 30px"
        >Etech.</v-app-bar-title
      >
      <v-spacer></v-spacer>
      <v-menu transition="slide-x-transition">
        <template v-slot:activator="{ props }">
          <v-btn
            v-bind="props"
            append-icon="mdi mdi-chevron-down"
            class="text-none"
            >Courses</v-btn
          >
        </template>
        <v-list>
          <v-list-item>
            <v-list-item-title>Course One</v-list-item-title>
            <v-list-item-title>Course Two</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
      <v-menu transition="slide-x-transition">
        <template v-slot:activator="{ props }">
          <v-btn
            v-bind="props"
            append-icon="mdi mdi-chevron-down"
            class="text-none"
            >Teachers</v-btn
          >
        </template>
        <v-list>
          <v-list-item>
            <v-list-item-title>Teacher one</v-list-item-title>
            <v-list-item-title>Teacher two</v-list-item-title>
            <v-list-item-title>Teacher three</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>
      <v-menu transition="slide-x-transition">
        <template v-slot:activator="{ props }">
          <v-btn
            v-bind="props"
            append-icon="mdi mdi-chevron-down"
            class="text-none"
            >Offers</v-btn
          >
        </template>
        <v-list>
          <v-list-item>
            <v-list-item-title>Offer one</v-list-item-title>
            <v-list-item-title>Offer two</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>

      <v-menu transition="slide-x-transition">
        <template v-slot:activator="{ props }">
          <v-btn v-bind="props" class="text-none">Contact</v-btn>
        </template>
      </v-menu>
      <v-btn variant="outlined" class="text-none" color="#CD7BDF">
        Sign in
      </v-btn>
      <v-btn class="text-none ml-2" color="#CD7BDF" variant="flat">
        Free Trial
      </v-btn>
    </v-app-bar>
    <v-row>
      <v-col cols="5" class="CG">
        <h1 class="CT" style="font-weight: 700; font-size: 54px">
          Devlop your
        </h1>
        <h1 class="CT" style="font-weight: 700; font-size: 54px">
          Skills in a new
        </h1>
        <h1 class="CT" style="font-weight: 700; font-size: 54px">
          and unique way
        </h1>
        <p class="text-grey CT mb-10">
          Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet velit.
          Aliquam vulputate velit imperdiet dolor tempor tristique.
        </p>
        <v-btn class="text-none CT" color="#CD7BDF" variant="flat">
          Enroll Now
        </v-btn>

        <v-icon
          color="#CD7BDF"
          icon="mdi mdi-play-circle"
          class="ml-4"
        ></v-icon>

        <span class="text-caption text-medium-emphasis font-weight-light">
          What's Etech?
        </span>
      </v-col>
      <v-col cols="7" class="justify-center">
        <div class="d-flex justify-center">
          <div class="c1 mt-16">
            <div class="c2">
              <v-img src="\1.webp" class="mt-16"></v-img>
            </div>
            <v-card
              style="margin-left: -400px"
              max-width="344"
              max-height="80"
              subtitle="Online Corses "
              title="50 +"
              color="#F5E9FB"
              class="opacity-70"
            >
              <template v-slot:prepend>
                <v-icon color="#CD7BDF" icon="mdi mdi-share-circle"></v-icon>
              </template>
            </v-card>
            <v-card
              style="margin-left: -180px; margin-top: 300px; margin-right: 50px"
              max-width="344"
              max-height="150"
              subtitle="Today of 1000 student "
              title="UI Design Classes"
              color="#F5E9FB"
              class="opacity-70"
            >
              <template v-slot:prepend>
                <v-avatar size="24">
                  <v-img
                    alt="John"
                    src="https://cdn.vuetifyjs.com/images/john.png"
                  ></v-img>
                </v-avatar>
              </template>
              <template v-slot:actions>
                <v-btn class="text-none ml-15" color="#CD7BDF" variant="flat">
                  Join Now
                </v-btn>
              </template>
            </v-card>
            <v-card
              style="margin-right: -400px; margin-top: 100px"
              max-width=""
              max-height="150"
              subtitle="Online students "
              title="10 k"
              color="#F5E9FB"
              class="opacity-70"
            >
              <template v-slot:actions>
                <v-row align="center" class="spacer ml-8 mt-n6" no-gutters>
                  <v-col cols="4" sm="2" md="1">
                    <v-avatar size="36px">
                      <v-img
                        alt="Avatar"
                        src="https://cdn.vuetifyjs.com/images/john.png"
                      ></v-img>
                    </v-avatar>
                  </v-col>
                  <v-col cols="4" sm="2" md="1">
                    <v-avatar size="36px">
                      <v-img
                        alt="Avatar"
                        src="https://avatars0.githubusercontent.com/u/9064066?v=4&s=460"
                      ></v-img>
                    </v-avatar>
                  </v-col>
                  <v-col cols="4" sm="2" md="1">
                    <v-avatar size="36px">
                      <v-img
                        alt="Avatar"
                        src="https://cdn.vuetifyjs.com/images/john.png"
                      ></v-img>
                    </v-avatar>
                  </v-col>
                  <v-col cols="4" sm="2" md="1">
                    <v-avatar size="36px">
                      <v-img
                        alt="Avatar"
                        src="https://avatars2.githubusercontent.com/u/9064066?v=4&s=460"
                      ></v-img>
                    </v-avatar>
                  </v-col>
                  <v-col cols="4" sm="2" md="1">
                    <v-avatar size="36px" color="#CD7BDF"> +7 </v-avatar>
                  </v-col>
                </v-row>
              </template>
            </v-card>
          </div>
        </div>
      </v-col>
    </v-row>
  </div>
  <div  style="height: 80 px; width: 100%; background-color: #B672FF;"
   class="d-flex align-center justify-space-around">
<v-btn prepend-icon="mdi mdi-microsoft" variant="text" color="white">
  Microsoft
</v-btn>
<v-btn prepend-icon="mdi mdi-apple" variant="text" color="white">
  Apple
</v-btn>
<v-btn prepend-icon="mdi mdi-aws" variant="text" color="white">
  AWS
</v-btn>
<v-btn prepend-icon="mdi mdi-cordova" variant="text" color="white">
  Cordova
</v-btn>
<v-btn prepend-icon="mdi mdi-docker" variant="text" color="white">
  Docker
</v-btn>
<v-btn prepend-icon="mdi mdi-kubernetes" variant="text" color="white">
  Kubernete
</v-btn>
<v-btn prepend-icon="mdi mdi-vuetify" variant="text" color="white">
  Vuetify
</v-btn>
  </div>
</template>
<script setup>
const links = ["Home", "Shop", "About us", "Services", "Blog", "Contact us"];
</script>
<script>
export default {
  data: () => ({
    tab: null,
  }),
};
</script>
<style>
.CG {
  margin-top: 100px;
}
.CT {
  margin-left: 150px;
}
.topme {
  margin-top: 50px;
}
.c1 {
  width: 250px;
  height: 250px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  font-size: 24px;
  color: white;
  border: 3px dashed #cd7bdf;
  box-sizing: border-box;
}
.c2 {
  width: 230px;
  height: 230px;
  background-color: #cd7bdf;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  font-size: 16px;
  color: white;
  font-weight: bold;
}
</style>

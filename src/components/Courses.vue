<template>
  <div>
      <v-toolbar flat color="transparent">
      <v-toolbar-title
        class="text-h5 text-center"
        style="font-weight: 700; font-size: 35px"
        >Search Courses</v-toolbar-title>

    </v-toolbar>
    <v-row>
        <v-col cols="12" class="">
          <v-text-field
          label="Search for over 50+ courses  "
            type="text"
            variant="solo"
            clearable
            hide-details
            single-line
            prepend-inner-icon="mdi-magnify"
        density="compact"
        style="margin-left: 250px; margin-right: 250px;"
          >

            <template v-slot:append>
              <v-menu>
                <template v-slot:activator="{ props }">
                  <v-btn v-bind="props" class="text-none" color="#CD7BDF" variant="flat">
                    Search
                  </v-btn>
                </template>
              </v-menu>
            </template>
          </v-text-field>
        </v-col>
      </v-row>
      <v-row>
        <v-col cols="6">
          <div class="d-flex justify-center">
          <div class="c3 mt-16">
            <div class="c4">
                <div class="partie c5">
                  <v-img src="\1.webp"></v-img>
                </div>
                <div class="partie c6">
                    <v-img src="\2.webp"></v-img>
                </div>
                <div class="partie c7">
                    <v-img src="\3.webp"></v-img>
                </div>
                <div class="partie c8">
                    <v-img src="\1.png"></v-img>
                </div>
            </div>
          </div>
        </div>
        </v-col>
        <v-col cols="6">
          <h1 class="" style="font-weight: 700; font-size: 25px">
          Benifits From Our Oline
        </h1>
        <h1 class="" style="font-weight: 700; font-size: 25px">
          Learning
        </h1>

         <v-list lines="two">
      <v-list-item
        v-for="file in files"
        :key="file.title"
        :subtitle="file.subtitle"
        :title="file.title"

      >
        <template v-slot:prepend>
          <v-avatar :color="file.color">
            <v-icon color="white">{{ file.icon }}</v-icon>
          </v-avatar>
        </template>
      </v-list-item>
    </v-list>
        </v-col>
      </v-row>
  </div>
</template>
<script>
  export default {
    data: () => ({
      files: [
        {
          color: 'purple-lighten-1',
          icon: 'mdi mdi-school',
          subtitle: 'Donec vitae odio quis nisl dapibus malesuada',
          title: 'Online Degrees',
        },
        {
          color: 'pink-accent-1',
          icon: 'mdi mdi-book-open-variant',
          subtitle: 'Donec vitae odio quis nisl dapibus malesuada',
          title: 'Short Courses',
        },
          {
          color: 'purple-lighten-1',
          icon: 'mdi mdi-account',
          subtitle: 'Donec vitae odio quis nisl dapibus malesuada',
          title: 'Training From Experts',
        },
        {
          color: 'pink-accent-1',
          icon: 'mdi mdi-play',
          subtitle: 'Donec vitae odio quis nisl dapibus malesuada',
          title: '1.5k Video Courses',
        },
      ],

    }),
  }
</script>
<style scoped>
.v-list {
   background-color: #FAF4FB;
}
.c3 {
  width: 300px;
  height: 300px;
  border-radius: 20%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  font-size: 24px;
  color: white;
  border: 3px dashed #cd7bdf;
  box-sizing: border-box;
}
.c4 {
  width: 280px;
  height: 280px;
  background-color: #FAF4FB;
  border-radius: 20%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  font-size: 16px;
  color: white;
  font-weight: bold;
   overflow: hidden;
}
.partie {
  width: 50%;
  height: 50%;
  position: absolute;
}

.c5 {
  top: 0;
  left: 0;
  background-color: #FF8DA6; /* Rouge */
  border-bottom-right-radius: 40%;
}

.c6 {
  top: 0;
  left: 50%;
  background-color: #B672FF; /* Vert */
  border-bottom-left-radius: 40%;
}
.c7 {
  top: 50%;
  left: 0;
  background-color: #B672FF; /* Bleu */
  border-top-right-radius: 40%;
}

.c8 {
  top: 50%;
  left: 50%;
  background-color: #FF8DA6; /* Jaune */
  border-top-left-radius: 40%;
}
</style>

<template>
  <div class="mt-16">
    <v-row>
      <v-col cols="6">
        <h1 class="ml-16" style="font-weight: 700; font-size: 28px">
          If you are a certified teacher
        </h1>
        <h1 class="ml-16" style="font-weight: 700; font-size: 28px">
          Then become an instructor
        </h1>

        <p class="text-grey ml-16">
          Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet velit.
          Aliquam vulputate velit imperdiet dolor tempor tristique.
        </p>
        <h1 class="ml-16 mb-10" style="font-weight: 700; font-size: 28px">
          Enjoy many perks
        </h1>
        <v-row class="ml-8 mt-n8 mb-2">
          <v-col cols="6">
            <v-list lines="">
              <v-list-item
                v-for="file in files"
                :key="file.title"
                :title="file.title"
              >
                <template v-slot:prepend>
                  <v-icon color="#B672FF">mdi mdi-checkbox-blank-circle</v-icon>
                </template>
              </v-list-item>
            </v-list>
          </v-col>
          <v-col cols="6">
            <v-list lines="">
              <v-list-item
                v-for="folder in folders"
                :key="folder.title"
                :title="folder.title"
              >
                <template v-slot:prepend>
                  <v-icon color="#B672FF">mdi mdi-checkbox-blank-circle</v-icon>
                </template>
              </v-list-item>
            </v-list>
          </v-col>
        </v-row>
        <v-btn class="text-none ml-16" color="#CD7BDF" variant="flat">
          Become an Instructor
        </v-btn>
      </v-col>
      <v-col cols="6">
        <div class="d-flex justify-center">
          <div class="cc1 mt-16">
            <div class="cc2">
              <v-img src="\2.png" contain class="ma-8"></v-img>
            </div>
          </div>
        </div>
      </v-col>
    </v-row>
  </div>
</template>
<script>
export default {
  data: () => ({
    files: [
      {
        title: "Online Order",
      },
      {
        title: "24/7 Service",
      },
      {
        title: "Clean Kitchen",
      },
      {
        title: "Clean Kitchen",
      },
    ],
    folders: [
      {
        title: "Pre-Reservation",
      },
      {
        title: "Organized Foodies Place",
      },
      {
        title: "Super Chefs",
      },
      {
        title: "Clean Kitchen",
      },
    ],
  }),
};
</script>
<style scoped>
.v-list {
  background-color: #faf4fb;
}
.cc1 {
  width: 250px;
  height: 300px;
  border-bottom-left-radius: 50%;
  border-bottom-right-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  font-size: 24px;
  color: white;
  border: 3px dashed #cd7bdf;
  box-sizing: border-box;
}
.cc2 {
  width: 230px;
  height: 270px;
  background-color: #cd7bdf;
  border-bottom-left-radius: 50%;
  border-bottom-right-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  font-size: 16px;
  color: white;
  font-weight: bold;
}
</style>

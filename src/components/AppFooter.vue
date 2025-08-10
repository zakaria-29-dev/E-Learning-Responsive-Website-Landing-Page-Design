<template>
  <v-footer style="background-color: #B672FF">
    <v-card
      flat
      tile
      class="text-white py-12 px-5"
      width="100%"
      color="transparent"
    >
      <v-row>
        <v-col cols="12" xs="12" sm="6" md="4" class="pa-16">
          <v-toolbar color="transparent" flat>
            <v-toolbar-title class="ml-4 text-white">
              <span class="">E</span><strong>tech.</strong>
            </v-toolbar-title>
          </v-toolbar>
          <v-card-text class="pt-0">
            <v-btn
              v-for="icon in icons"
              :key="icon"
              class="mx-1 text-purple"
              icon
              outlined
              small
            >
              <v-icon size="20px">
                {{ icon }}
              </v-icon>
            </v-btn>
          </v-card-text>
        </v-col>
        <v-col cols="12" xs="12" sm="6" md="2">
          <v-card-text class="white--text pt-0">
            <h3>About</h3>
          </v-card-text>
          <v-card-text class="grey--text"> How it Work</v-card-text>
          <v-card-text class="grey--text mt-n4"> Our Promrams </v-card-text>
          <v-card-text class="grey--text mt-n4"> Promotions </v-card-text>
          <v-card-text class="grey--text mt-n4"> Refer A Friend </v-card-text>
        </v-col>
        <v-col cols="12" xs="12" sm="6" md="2">
          <v-card-text class="white--text pt-0">
            <h3>Dellvery</h3>
          </v-card-text>
          <v-card-text class="grey--text"> Cost on Delevery </v-card-text>
          <v-card-text class="grey--text mt-n4"> Payment Method </v-card-text>
          <v-card-text class="grey--text mt-n4"> Delevery Astus </v-card-text>
          <v-card-text class="grey--text mt-n4"> Returns </v-card-text>
        </v-col>
        <v-col cols="12" xs="12" sm="6" md="4">
          <v-card-text class="white--text pt-0">
            <h3>Contact</h3>
          </v-card-text>
          <v-card-text class="grey--text"> AAE IdeaPro </v-card-text>
          <v-card-text class="grey--text mt-n4">
            216 / C EAST Road
          </v-card-text>
          <v-card-text class="grey--text mt-n4"> aae.idapro.com </v-card-text>
          <v-card-text class="grey--text mt-n4"> -B8254552214 </v-card-text>
        </v-col>
      </v-row>
    </v-card>
  </v-footer>
</template>

<script>
export default {
  data: () => ({
    icons: [
      "mdi mdi-apple",
      "mdi mdi-google-plus",
      "mdi mdi-twitter",
      "mdi mdi-facebook",
    ],
  }),
};
</script>

<style></style>

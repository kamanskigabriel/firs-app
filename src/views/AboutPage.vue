<template>
  <ion-page>
    <ion-content class="ion-text-center">
      <ion-header>
        <ion-toolbar>
          <ion-buttons slot="start">
            <ion-button color="primary" router-link="/">
              Voltar
            </ion-button>
          </ion-buttons>
        </ion-toolbar>
      </ion-header>
      <ion-title>Sobre</ion-title>
      <ion-text>
       Versão 1.0.0
      </ion-text>
    </ion-content>
  </ion-page>
</template>
<script setup lang="ts">
import { IonContent, IonTitle, IonPage, IonHeader, IonButtons, IonToolbar, IonButton, IonText } from '@ionic/vue';
</script>
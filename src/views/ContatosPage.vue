<template>
    <ion-page>
        <ion-content>
            <ion-header>
                <ion-toolbar>
                    <ion-buttons slot="start">
                        <ion-button color="primary" router-link="/">
                            Voltar
                        </ion-button>
                    </ion-buttons>
                </ion-toolbar>
            </ion-header>
            <ion-title>Contatos</ion-title>
            <ion-button :disabled="desabilitarbotao" @click="incrementar()">Contador</ion-button>
            <ion-tittle>{{ valor }}</ion-tittle>
        </ion-content>
    </ion-page>
</template>
<script setup lang="ts">
import { IonContent, IonTitle, IonButton, IonPage, IonHeader, IonButtons, IonToolbar } from '@ionic/vue';
import { ref, computed } from 'vue';
const valor = ref(0);
const incrementar = () => {
    valor.value = valor.value + 1;
}
const desabilitarbotao   = computed(()=> {return valor.value === 67})
</script>
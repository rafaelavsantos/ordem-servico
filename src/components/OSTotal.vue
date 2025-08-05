<template>
    <v-card>
        <v-table>
            <tbody>
                <tr>
                    <td><b>Subtotal</b></td>
                    <td class="text-right">R$ {{ subTotal }}</td>
                </tr>

                <tr>
                    <td><b>Desconto</b></td>
                    <td>
                        <div class="text-tight d-flex">
                            <v-text-field 
                            v-model="discountValue" variant="outlined" density="compact" hide-details class="mr-2" />

                            <v-select v-model="discountType" variant="outlined" density="compact" :items="['%', 'R$']" hide-details
                                style="max-width: 90px;" />
                        </div>
                    </td>
                </tr>

                <tr>
                    <td><b>Total</b></td>
                    <td class="text-right">R$ {{ total }}</td>
                </tr>
            </tbody>
        </v-table>
    </v-card>
</template>

<script setup>
import { useServiceOrderStore } from '@/stores/orderStore';

const serviceOrder = useServiceOrderStore();

const { subTotal, total, discountType, discountValue } = storeToRefs(serviceOrder);

</script>
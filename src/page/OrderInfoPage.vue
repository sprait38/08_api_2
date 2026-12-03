<!-- eslint-disable vue/no-parsing-error -->
<!-- eslint-disable import/no-duplicates -->
<!-- eslint-disable import/no-duplicates -->
<!-- eslint-disable import/no-extraneous-dependencies -->
<!-- eslint-disable max-len -->
<template>
  <main class="content container" v-if="orderInfo">
    <div class="content__top">
      <ul class="breadcrumbs">
        <li class="breadcrumbs__item">
          <router-link class="breadcrumbs__link" :to="{ name: 'main' }">
            Каталог
          </router-link>
        </li>
        <li class="breadcrumbs__item">
          <router-link class="breadcrumbs__link" :to="{ name: 'cart' }">
            Корзина
          </router-link>
        </li>
        <li class="breadcrumbs__item">
          <router-link class="breadcrumbs__link" :to="{ name: 'order' }">
            Оформление заказа
          </router-link>
        </li>
      </ul>

      <h1 class="content__title">
        Заказ оформлен <span>№{{ orderNumber }}</span>
      </h1>
    </div>

    <section class="cart">
      <form class="cart__form form" action="#" method="POST" @submit.prevent>
        <div class="cart__field">
          <p class="cart__message">
            Благодарим за&nbsp;выбор нашего магазина. На&nbsp;Вашу почту придет письмо с&nbsp;деталями заказа.
            Наши менеджеры свяжутся с&nbsp;Вами в&nbsp;течение часа для уточнения деталей доставки.
          </p>

          <ul class="dictionary">
            <li class="dictionary__item">
              <span class="dictionary__key">
                Получатель
              </span>
              <span class="dictionary__value">
                {{ orderInfo.name }}
              </span>
            </li>
            <li class="dictionary__item">
              <span class="dictionary__key">
                Адрес доставки
              </span>
              <span class="dictionary__value">
                {{ orderInfo.address }}
              </span>
            </li>
            <li class="dictionary__item">
              <span class="dictionary__key">
                Телефон
              </span>
              <span class="dictionary__value">
                {{ orderInfo.phone }}
              </span>
            </li>
            <li class="dictionary__item">
              <span class="dictionary__key">
                Email
              </span>
              <span class="dictionary__value">
                {{ orderInfo.email }}
              </span>
            </li>
            <li class="dictionary__item">
              <span class="dictionary__key">
                Способ оплаты
              </span>
              <span class="dictionary__value">
                картой при получении
              </span>
            </li>
          </ul>
        </div>

        <div class="cart__block">
          <ul class="cart__orders">
            <li class="cart__order" v-for="item in items" :key="item.id">
              <h3>{{ item.product.title }}</h3>
              <b>{{ item.product.price | numberFormat }} ₽</b>
              <span>Артикул: {{ item.product.id }} ({{ item.quantity }} шт.)</span>
            </li>
          </ul>
          <div class="cart__total">
            <p>Итого: <b>{{ itemsCountText }}</b> на сумму <b>{{ totalPrice | numberFormat }} ₽</b></p>
          </div>
        </div>
      </form>
    </section>
  </main>
  <main class="content container" v-else-if="loadingFailed">
    Не удалось загрузить информацию о заказе
    <button @click.prevent="loadOrder">Попробуйте еще раз</button>
  </main>
  <main class="content container" v-else>
    Загрузка заказа...
  </main>
</template>

<script>
import numberFormat from '@/helpers/numberFormat';
import pluralize from '@/helpers/pluralize';

export default {
  filters: { numberFormat },
  data() {
    return {
      loadingFailed: false,
    };
  },
  computed: {
    orderInfo() {
      return this.$store.state.orderInfo;
    },
    orderNumber() {
      if (!this.orderInfo) {
        return '';
      }
      return this.orderInfo.basket ? this.orderInfo.basket.id : this.orderInfo.id;
    },
    items() {
      return this.orderInfo && this.orderInfo.basket && this.orderInfo.basket.items
        ? this.orderInfo.basket.items
        : [];
    },
    itemsCountText() {
      return `${this.items.length} ${pluralize(this.items.length, ['товар', 'товара', 'товаров'])}`;
    },
    totalPrice() {
      if (!this.orderInfo) {
        return 0;
      }
      if (typeof this.orderInfo.totalPrice === 'number') {
        return this.orderInfo.totalPrice;
      }
      return this.items.reduce((sum, item) => sum + (item.product.price * item.quantity), 0);
    },
  },
  created() {
    this.loadOrder();
  },
  methods: {
    loadOrder() {
      const orderId = this.$route.params.id;
      if (this.orderInfo && String(this.orderInfo.id) === String(orderId)) {
        return;
      }
      this.loadingFailed = false;
      this.$store.dispatch('loadOrderInfo', orderId)
        .catch(() => {
          this.loadingFailed = true;
        });
    },
  },
};
</script>

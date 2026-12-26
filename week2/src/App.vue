<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue';

const user = ref({ username: '', password: '' });
const isLogin = ref(false);

const getProducts = async () => {
  try {
    const res = await axios.get(
      'https://ec-course-api.hexschool.io/v2/api/pft_dessert/admin/products',
    );
    products.value = res.data.products;
  } catch (error) {
    console.log(error.response);
  }
};
const login = async () => {
  try {
    const res = await axios.post(
      'https://ec-course-api.hexschool.io/v2/admin/signin',
      user.value,
    );
    const { token, expired } = res.data;
    document.cookie = `token = ${token}; expires = ${new Date(expired)}`;
    axios.defaults.headers.common.Authorization = token;
    isLogin.value = true;
    getProducts();
  } catch (error) {
    console.log(error.response);
  }
};

const checkLogin = async (token) => {
  try {
    axios.defaults.headers.common.Authorization = token;
    await axios.post('https://ec-course-api.hexschool.io/v2/api/user/check');
    isLogin.value = true;
    getProducts();
  } catch (error) {
    console.log(error.response);
  }
};

onMounted(() => {
  const token = document.cookie.replace(
    /(?:(?:^|.*;\s*)token\s*=\s*([^;]*).*$)|^.*$/,
    '$1',
  );
  if (token) {
    checkLogin(token);
  }
});

const products = ref([]);
const pickedPd = ref(null);
</script>

<template>
  <div>
    <!-- 登入後 -->
    <div v-if="isLogin">
      <div class="container">
        <div class="row py-3">
          <div class="col-md-6">
            <h2>產品列表</h2>
            <table class="table table-hover mt-4">
              <thead>
                <tr>
                  <th width="150">產品名稱</th>
                  <th width="120">原價</th>
                  <th width="120">售價</th>
                  <th width="150">是否啟用</th>
                  <th width="120">查看細節</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="product in products" :key="product.id">
                  <td width="150">{{ product.title }}</td>
                  <td width="120">
                    {{ product.origin_price }}
                  </td>
                  <td width="120">
                    {{ product.price }}
                  </td>
                  <td width="150">
                    <span v-if="product.is_enabled" class="text-success"
                      >啟用</span
                    >
                    <span v-else>未啟用</span>
                  </td>
                  <td width="120">
                    <button
                      type="button"
                      class="btn btn-primary"
                      @click="pickedPd = product"
                    >
                      查看細節
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
            <p>
              目前有 <span>{{ products.length }}</span> 項產品
            </p>
          </div>
          <div class="col-md-6">
            <h2>單一產品細節</h2>
            <template v-if="pickedPd">
              <div class="card mb-3">
                <img
                  :src="pickedPd.imageUrl"
                  class="card-img-top primary-image"
                  alt="主圖"
                />
                <div class="card-body">
                  <h5 class="card-title">
                    {{ pickedPd.title }}
                    <span class="badge bg-primary ms-2">{{
                      pickedPd.category
                    }}</span>
                  </h5>
                  <p class="card-text">商品描述：{{ pickedPd.description }}</p>
                  <p class="card-text">商品內容：{{ pickedPd.content }}</p>
                  <div class="d-flex">
                    <p class="card-text text-secondary">
                      <del>{{ pickedPd.origin_price }}</del>
                    </p>
                    <p class="card-text mx-2">{{ pickedPd.price }}</p>
                    元 / {{ pickedPd.unit }}
                  </div>
                </div>
              </div>
              <template
                v-for="(photo, index) in pickedPd.imagesUrl"
                :key="photo"
              >
                <img
                  :src="photo"
                  :alt="'圖片' + (index + 1)"
                  class="images m-2"
                />
              </template>
            </template>
            <p v-else class="text-secondary">請選擇一個商品查看</p>
          </div>
        </div>
      </div>
    </div>

    <div v-else class="container">
      <div class="row justify-content-center">
        <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
        <div class="col-8">
          <form id="form" class="form-signin" @submit.prevent="login">
            <div class="form-floating mb-3">
              <input
                type="email"
                v-model="user.username"
                class="form-control"
                id="username"
                placeholder="name@example.com"
                required
                autofocus
              />
              <label for="username">Email address</label>
            </div>
            <div class="form-floating">
              <input
                type="password"
                v-model="user.password"
                class="form-control"
                id="password"
                placeholder="Password"
                required
              />
              <label for="password">Password</label>
            </div>
            <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
              登入
            </button>
          </form>
        </div>
      </div>
      <p class="mt-5 mb-3 text-muted">&copy; 2021~∞ - 六角學院</p>
    </div>
  </div>
</template>

<style scoped>
img {
  object-fit: contain;
  max-width: 100%;
}

.primary-image {
  height: 300px;
}

.images {
  height: 150px;
}
</style>

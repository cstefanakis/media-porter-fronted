<template>
  <div class="login-container">
    <h2>Login</h2>

    <form @submit.prevent="login">
      <div>
        <label>Email or Username</label>
        <input
          type="text"
          v-model="usernameOrEmail"
          required
        />
      </div>

      <div>
        <label>Password</label>
        <input
          type="password"
          v-model="password"
          required
        />
      </div>

      <button type="submit">Login</button>

      <p v-if="error" class="error">{{ error }}</p>
    </form>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "Login",

  data() {
    return {
      usernameOrEmail: "",
      password: "",
      error: null
    };
  },

  methods: {
    async login() {
      this.error = null;

      try {
        const response = await axios.post(
          "http://localhost:8081/api/auth/login",
          {
            usernameOrEmail: this.usernameOrEmail,
            password: this.password
          }
        );
        const token = response.data.accessToken;

        localStorage.setItem("token", token);
        console.log("response.data:", response.data);
        this.$router.push("/");

      } catch (err) {
        if (err.response && err.response.data) {
          this.error = err.response.data.message || "Invalid credentials";
        } else {
          this.error = "Backend not reachable";
        }
      }
    }
  }
};
</script>

<style scoped>
.login-container {
  max-width: 400px;
  margin: 2rem auto;
}

.error {
  color: red;
  margin-top: 1rem;
}
</style>

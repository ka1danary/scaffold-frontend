<template>
  <div class="bg-white p-10 rounded-xl shadow-md w-full max-w-md">
    <h1>
      Авторизация
    </h1>

    <form class="flex flex-col gap-5" @submit.prevent="onSubmit">
      <SInput v-model="email" type="email" placeholder="Email" :name="EMAIL_FIELD_NAME" autocomplete="email"
        :errorMessage="emailError" label="Введите почту" />
      <SInput v-model="password" type="password" autocomplete="current-password" :errorMessage="passwordError"
        :name="PASSWORD_FIELD_NAME" placeholder="Пароль" label="Введите пароль" />
      <SButton type="submit">
        Войти в аккаунт
      </SButton>
    </form>
  </div>
</template>

<script setup lang="ts">
import { useField, useForm } from 'vee-validate'
import { SInput, SButton } from '@scaffold-org/scaffold-uikit'
import { useUserLogin } from '@/features/users/auth'

import { EMAIL_FIELD_NAME, loginFormValidationSchema, PASSWORD_FIELD_NAME } from '../config/validation'

const { handleSubmit } = useForm({
  validationSchema: loginFormValidationSchema
})

const { value: email, errorMessage: emailError } = useField<string>(EMAIL_FIELD_NAME)
const { value: password, errorMessage: passwordError } = useField<string>(PASSWORD_FIELD_NAME)

const { toLogin } = useUserLogin()

const submitHandler = (): void => {
  toLogin({
    email: email.value,
    password: password.value
  })
}

const onSubmit = handleSubmit(submitHandler)

</script>

<style scoped></style>
<template>
  <main class="jogo">
    <h1>Jogo de Adivinhação</h1>
    <p>Adivinhe o número secreto entre 1 e 10.</p>
    <form @submit.prevent="tentar">
      <input type="number" v-model.number="palpite" min="1" max="10" placeholder="Digite um número" aria-label="Seu palpite" :disabled="fimDeJogo" required />
      <button :disabled="fimDeJogo">Tentar</button>
    </form>
    <p aria-live="polite">{{ mensagem }}</p>
    <p>Tentativas: {{ tentativas }} / 5</p>
    <button @click="novaPartida">Nova partida</button>
  </main>
</template>
<script>
export default {
  data() {
    return { numeroSecreto: Math.floor(Math.random() * 10) + 1, palpite: null, tentativas: 0, mensagem: '', fimDeJogo: false }
  },
  methods: {
    tentar() {
      if (this.fimDeJogo) return
      if (!Number.isInteger(this.palpite) || this.palpite < 1 || this.palpite > 10) {
        this.mensagem = 'Digite um número entre 1 e 10!'
        return
      }
      this.tentativas++
      if (this.palpite === this.numeroSecreto) {
        this.mensagem = 'Parabéns! Você acertou!'
        this.fimDeJogo = true
      } else if (this.tentativas === 5) {
        this.mensagem = 'Fim de jogo! O número era ' + this.numeroSecreto
        this.fimDeJogo = true
      } else {
        this.mensagem = this.palpite < this.numeroSecreto ? 'O número secreto é maior!' : 'O número secreto é menor!'
      }
      this.palpite = null
    },
    novaPartida() {
      this.numeroSecreto = Math.floor(Math.random() * 10) + 1
      this.palpite = null
      this.tentativas = 0
      this.mensagem = ''
      this.fimDeJogo = false
    }
  }
}
</script>
<style>
* { box-sizing: border-box; }
body { margin: 0; background: #e8f3ee; font-family: Arial, sans-serif; color: #222; }
.jogo { max-width: 440px; margin: 80px auto; padding: 30px; background: white; border-radius: 12px; text-align: center; box-shadow: 0 4px 20px #0001; }
input { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ccc; border-radius: 5px; }
button { padding: 12px 20px; margin: 5px; background: #237653; color: white; border: none; border-radius: 5px; cursor: pointer; }
button:disabled { background: #aaa; cursor: not-allowed; }
@media (max-width: 480px) { .jogo { margin: 30px 12px; } }
</style>

# 👓⌚ Reconhecimento de Objetos com Machine Learning

Aplicação web que usa a **webcam** para reconhecer objetos em tempo real. O modelo identifica duas classes: **Óculos** e **Relógio**.

[**▶ Testar no navegador**](https://maribarbalho.github.io/Reconhecimento-Machine-Learning/)

> Ao abrir, o navegador pede permissão para usar a câmera. As imagens são processadas no seu próprio computador e não são enviadas para nenhum servidor.

---

## 🧠 Como funciona

1. O modelo de classificação de imagens foi treinado no **[Teachable Machine](https://teachablemachine.withgoogle.com/)** com fotos das duas classes.
2. O modelo exportado (`model.json`, `weights.bin` e `metadata.json`) é carregado no navegador com **TensorFlow.js**.
3. Ao clicar em **iniciar**, a webcam é ativada e cada quadro do vídeo é classificado, mostrando a probabilidade de cada classe.
4. O botão **parar** encerra a câmera.

## 🛠️ Tecnologias

- HTML, CSS e JavaScript
- TensorFlow.js
- Teachable Machine (`@teachablemachine/image`)
- GitHub Pages (publicação)

## 📁 Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Interface e lógica de captura e predição |
| `model.json` / `weights.bin` | Modelo treinado e seus pesos |
| `metadata.json` | Classes e tamanho de imagem do modelo |

## ▶️ Como executar localmente

Por causa da câmera e do carregamento do modelo, a página precisa ser aberta por um servidor local (não funciona com duplo clique no arquivo):

```bash
git clone https://github.com/maribarbalho/Reconhecimento-Machine-Learning.git
cd Reconhecimento-Machine-Learning
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

---

**Mariana Barbalho** · [Portfólio](https://maribarbalho.github.io/)

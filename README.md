# ☁️ Nublify - Primeiros Passos em IA e Cloud (AWS)

Repositório desenvolvido como parte do desafio prático do bootcamp **Nublify - Primeiros passos em IA e Cloud**, realizado na plataforma **DIO (Digital Innovation One)** em parceria com a **Nublify**.

---

## 🎯 Objetivo do Projeto

Explorar, testar e documentar o uso prático de serviços gerenciados de Inteligência Artificial da **AWS**, com foco em visão computacional e reconhecimento de padrões em imagens.

---

## 🛠️ Serviços AWS Explorados

| Serviço | Tipo | Aplicação |
| :--- | :--- | :--- |
| **Amazon Rekognition** | Visão Computacional | Detecção de rótulos (*labels*), objetos, pessoas e acurácia visual (*Confidence Score*) |
| **Amazon Textract** | OCR Inteligente | Extração de dados estruturados, formulários e tabelas em documentos digitalizados |
| **Amazon Comprehend** | Processamento de Linguagem Natural (NLP) | Análise de sentimentos e mineração de entidades textuais |

---

## 🧪 Execução Prática

### Teste de Visão Computacional (Amazon Rekognition)
- **Cenário:** Análise de elementos visuais e contexto urbano em imagem de teste.
- **Resultado:** A IA identificou com alta taxa de confiança (>98%) elementos como `Neighborhood`, `City`, `Road`, `Street`, `Urban` e `Person`, gerando delimitadores visuais (*Bounding Boxes*).

> **Comprovação do teste no console AWS:**

![Rekognition Teste](rekognition-teste.png)

---

## 💡 Insights e Aprendizados

- **Serviços Gerenciados Serverless:** A AWS permite integrar soluções avançadas de Machine Learning sem necessidade de treinar modelos do zero ou provisionar infraestrutura complexa.
- **Produtividade e Time-to-Market:** Pipelines de reconhecimento de imagem podem ser consumidos via API/SDK em minutos com altíssima precisão.
- **Otimização de Custos:** O modelo de cobrança sob demanda (*pay-as-you-go*) reduz custos operacionais em pipelines de automação e moderação de mídia.

---

## 👤 Autor

Desenvolvido por **Ualace Araújo**.

- **GitHub:** [UalaceAraujo](https://github.com/UalaceAraujo)
- **LinkedIn:** [Ualace Araújo](https://www.linkedin.com/in/ualacearaujo)

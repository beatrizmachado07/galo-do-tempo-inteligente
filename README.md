# 🐓 Galo do Tempo Inteligente

## 📌 Sobre o Projeto

O **Galo do Tempo Inteligente** é um projeto acadêmico desenvolvido na disciplina de **Computação em Nuvem**, na **FATEC Americana**.

A proposta do projeto é utilizar conceitos de **Internet das Coisas (IoT)** e **Computação em Nuvem** para coletar dados do ambiente e utilizá-los em uma aplicação desenvolvida em **PHP**.

O sistema utiliza um **sensor DHT11**, conectado a um **ESP32**, para realizar a coleta de informações de **temperatura e umidade**. Esses dados são enviados por Wi-Fi para a plataforma **ThingSpeak** e posteriormente consultados pela aplicação através de uma **API**.

A aplicação utiliza os dados recebidos para atualizar visualmente o **Galo do Tempo**, permitindo demonstrar a relação entre os dados coletados e a representação apresentada ao usuário.

A mudança visual do Galo é determinada de acordo com a **umidade relativa do ar**, seguindo as seguintes classificações:

- ☀️ **Seco:** até **39%** de umidade.
- ⛅ **Normal:** de **40% a 69%** de umidade.
- ⛈️ **Úmido:** acima de **69%** de umidade.

Dessa forma, o projeto combina a coleta de dados por meio de um dispositivo IoT com o armazenamento e disponibilização dessas informações em nuvem, utilizando a API para apresentar os resultados de maneira visual e interativa na aplicação.

---

## 🎯 Objetivo

O objetivo do projeto é demonstrar, de forma prática, a integração entre:

- Sensor DHT11;
- ESP32;
- Comunicação Wi-Fi;
- ThingSpeak API;
- Aplicação desenvolvida em HTML5, CSS3, JavaScript e PHP;
- Conceitos de Computação em Nuvem.

A proposta também permite visualizar de maneira simples como informações coletadas por um dispositivo podem ser enviadas para a nuvem e posteriormente utilizadas por uma aplicação.

---

## 📸 Capturas do Sistema

![Galo Azul](./img/galoazul.jpeg)

![Galo Rosa](./img/galorosa.jpeg)

![Galo Roxo](./img/galoroxo.jpeg)

---

## 🔗 Acesso ao Projeto

Você pode acessar o repositório do projeto através do link abaixo:

[Galo do Tempo Inteligente no GitHub](https://github.com/beatrizmachado07/galo-do-tempo-inteligente)
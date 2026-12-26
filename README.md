<div align="center">

<img src="public/logo.jpeg" alt="Logo do GestFlux" width="128" />

# GestFlux

**Redirecionando vidas para o cuidado certo, no tempo certo.**

O GestFlux ajuda o paciente a encontrar o melhor hospital disponível no momento, considerando localização, especialidade
e lotação.

[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)
![Status](https://img.shields.io/badge/status-MVP-orange)
![React](https://img.shields.io/badge/React-19-61DAFB)

[**Abrir o GestFlux**](https://gestflux.vercel.app)

</div>

> ⚠️ **Importante:** o GestFlux é um MVP em desenvolvimento. A lotação, a fila, o tempo de espera e as especialidades são
> **simulados**, e a localização é fixa em Manaíra, João Pessoa. Não use o aplicativo para decidir para onde ir numa
> emergência: ligue **192** (SAMU).

---

## 📑 Sumário

- [Sobre](#-sobre)
- [Como funciona](#-como-funciona)
- [Funcionalidades](#-funcionalidades)
- [Capturas de tela](#-capturas-de-tela)
- [Requisitos](#-requisitos)
- [Instalação](#-instalação)
- [Status do projeto](#-status-do-projeto)
- [Roadmap](#-roadmap)
- [Suporte](#-suporte)
- [Licença](#-licença)

---

## 📖 Sobre

O **GestFlux** é uma plataforma desenvolvida para otimizar o fluxo de pacientes em hospitais e unidades de saúde. O
objetivo é direcionar cada pessoa para o melhor hospital disponível no momento.

Com dados e geolocalização, queremos reduzir o tempo de espera e a sobrecarga no sistema de saúde, para que o paciente
chegue aonde será atendido mais rápido.

---

## 🔄 Como funciona

```mermaid
flowchart TD
    A["1. 🏠 Tela inicial"] --> B["2. 📝 Perguntas de triagem"]
    B --> C["3. 🗺️ Mapa e lista de hospitais"]
    C --> D["4. 🚗 Rota no Google Maps"]
```

1. Na tela inicial, toque em **EMERGÊNCIA**.
2. Responda às perguntas sobre os seus sintomas.
3. Veja os hospitais no mapa e na lista.
4. Toque em **Rota** para abrir o caminho no Google Maps.

---

## ✨ Funcionalidades

- 🗺️ **Mapa de hospitais**, com nomes e posições do OpenStreetMap
- 📝 **Triagem**, com perguntas rápidas sobre os sintomas
- 📏 **Distância** em linha reta até cada hospital, a partir de um ponto fixo em Manaíra
- 🚦 **Lotação** (vazio, moderado ou lotado), hoje simulada
- 📱 **Interface responsiva**, para celular e computador

---

## 📸 Capturas de tela

<!-- TODO: Adicionar capturas de tela (sugestão: docs/images/) -->

*Em breve.*

---

## 💻 Requisitos

| Item | Requisito |
|---|---|
| **Para usar** | Um navegador atualizado e acesso à internet |
| **Para rodar no seu computador** | [Node.js](https://nodejs.org) e npm |

---

## 📥 Instalação

Para usar, basta abrir o [site](https://gestflux.vercel.app). Para rodar no seu computador:

### 1. Baixe o projeto

```bash
git clone https://github.com/jsrian/Gestflux.git
cd Gestflux
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Inicie

```bash
npm run dev
```

Abra no navegador o endereço que aparecer no terminal.

---

## 🚧 Status do projeto

| Módulo | Status |
|---|---|
| Telas e layout | Funciona |
| Mapa e lista de hospitais | Funciona |
| Triagem | Parcial: o resultado ainda não aparece no mapa |
| Distância e rota | Parcial: partem de um ponto fixo |
| Lotação, fila, espera e especialidades | Simuladas |
| Consultas e exames, notificações e perfil | Só visual |

---

## 🧭 Roadmap

O que vem nas próximas versões está no [ROADMAP](docs/ROADMAP.md).

---

## 💬 Suporte

Encontrou um problema ou tem uma sugestão? Abra uma [**issue**](https://github.com/jsrian/Gestflux/issues) descrevendo:

- o que você estava fazendo;
- o que aconteceu;
- o que esperava que acontecesse;
- se possível, uma captura de tela.

---

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

<div align="center">

Desenvolvido por **José Rian**

</div>

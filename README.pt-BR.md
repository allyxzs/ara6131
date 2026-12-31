# 🎨 ARA 6131 · Organizador · Hobbies Criativos

[![CI](https://github.com/allyxzs/ara6131/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6131/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara6131/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara6131/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara6131/)

## Sobre
Agent local-first e trilíngue de lazer para **Hobbies Criativos** no papel de **Organizador**. **Função:** Materiais e cantinho criativo. Organize registros, equipamentos, checklists e responsabilidades.

- 🎨 Materiais e cantinho criativo
- 🎨 Hobbies Criativos: mantenha registros organizados por grupo e data
- 🎨 Confira antes o tempo, horários e regras locais
- 🎨 Deixe espaço no plano para descanso e surpresas

## Print
![ARA 6131 screenshot](docs/screenshot.png)

## Demonstração
![ARA 6131 demo](docs/demo.gif)

## Como usar
Abra a página ao vivo, escolha English, Português ou Español (a escolha fica salva) e use as ferramentas da página. Suas entradas são salvas automaticamente neste navegador — dados de viagem, localização, fotos e família nunca saem deste aparelho.

## Privacidade e limites
Privado por desenho: dados de viagem, localização, fotos e família nunca saem deste aparelho. Sem contas e sem rastreamento — tudo fica salvo só no seu navegador (localStorage). Ferramenta educativa de lazer: confira sempre previsões oficiais de tempo e maré, regras do parque e orientações de segurança antes de ir, e respeite as regras locais e a natureza.

## Desenvolvimento
Crystal is the primary language: the tested core lives in `src/ara6131.cr` with specs in `spec/ara6131_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```

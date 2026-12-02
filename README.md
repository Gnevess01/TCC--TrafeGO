<div align="center">

# 🚚 TrafeGO

### Sistema de Gestão Operacional para Transportadora de Eletrodomésticos

[![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

**Trabalho de Conclusão de Curso — Curso Técnico em Informática Integrado ao Ensino Médio**
**Instituto Federal do Paraná — Campus Pinhais | 2026**

</div>

---

## 📋 Sobre o Projeto

O **TrafeGO** é um sistema multiplataforma desenvolvido para auxiliar a gestão de operações, dados e documentos de uma transportadora de eletrodomésticos. O projeto nasceu da observação de que muitas transportadoras ainda operam de forma descentralizada, enfrentando dificuldades na administração de notas fiscais, armazenamento de documentos, controle de despesas e comunicação entre motoristas e equipe administrativa.

### 🎯 Objetivo

Centralizar as informações e facilitar o fluxo logístico, integrando funcionalidades de:

- 📄 Registro de notas fiscais com anexo de imagens
- 💰 Controle de despesas dos motoristas
- 🚛 Gerenciamento de veículos e frotas
- ✅ Fluxo de aprovação de documentos
- 🔐 Controle de acesso por perfil (administrador / motorista)

---

## 👥 Autores

| Nome | Turma |
|------|-------|
| Diego Vinicius Pinheiro Lima | INFO4 |
| Gabriel Pinheiro Scheuer | INFO4 |
| Guilherme Tetar da Cruz Neves | INFO4 |

**Orientador:** Prof. Gabriel Vinicius Canzi Candido
**Instituição:** Instituto Federal do Paraná — Campus Pinhais

---

## 🛠️ Tecnologias Utilizadas

### Front-end
- **React Native** com **Expo** — desenvolvimento multiplataforma (Android/iOS)
- **TypeScript** e **JavaScript**

### Back-end
- **Firebase Firestore** — banco de dados NoSQL em tempo real
- **Firebase Authentication** — autenticação e controle de acesso

### Qualidade de Código
- **Codacy** — análise estática de qualidade

---

## 🏗️ Arquitetura e Diagramas

Abaixo estão os principais diagramas que modelam o funcionamento e as regras do sistema TrafeGO:

### 🔄 Diagrama de Casos de Uso
Representa as interações entre os diferentes perfis de usuários (Usuário, Funcionário, Motorista, Gerente e Super ADM) e as funcionalidades do sistema.
<div align="center">
  
  <img src="./Diagrama Caso de Uso.jpeg" alt="Diagrama de Casos de Uso" width="400"/>
</div>

### ✅ Fluxo de Aprovação de Documentos
Demonstra o caminho que um documento percorre desde o cadastro inicial até a aprovação final, incluindo o tratamento de devoluções e rejeições.
<div align="center">
  <img src="./Fluxograma aprovação e processamento de documentos.jpg" alt="Fluxo de Aprovação de Documentos" width="500"/>
</div>

### 🧭 Diagrama de Navegação
Mostra o fluxo de telas do aplicativo e como os menus se adaptam de acordo com o perfil de acesso do usuário logado.
<div align="center">
  <img src="./Fluxogramanavegação.jpg" alt="Diagrama de Navegação" width="600"/>
</div>

---

## 📚 Documentação

Os documentos oficiais do projeto estão disponíveis na raiz deste repositório:

| Documento | Descrição | Link |
|-----------|-----------|------|
| 📘 **TCC Completo** | Monografia completa do Trabalho de Conclusão de Curso | [TCC-TrafeGo.pdf](./TCC-TrafeGo.pdf) |
| 📊 **Avaliação de Qualidade (Codacy)** | Relatório de análise estática de qualidade do código | [Avaliação-Codacy.docx.pdf](./Avaliação-Codacy.docx.pdf) |
| 📐 **Projeto de Aplicação** | Documento de projeto e arquitetura da aplicação | [ProjetoAplicaçãoTCC.pdf](./ProjetoAplicaçãoTCC.pdf) |
| 🎨 **Guia de Estilos** | Diretrizes visuais e de interface do sistema | [Guia de estilos.pdf](./Guia%20de%20estilos.pdf) |
| 📋 **Requisitos do Sistema** | Levantamento de requisitos funcionais e não funcionais | [Requisitos do Sistema.pdf](./Requisitos%20do%20Sistema.pdf) |

> 💡 **Dica:** Para visualizar os PDFs diretamente no GitHub, basta clicar nos links acima. O GitHub renderiza PDFs nativamente no navegador.

---

## 📈 Qualidade do Código — Codacy

O projeto foi avaliado com a ferramenta **Codacy** (branch `avaliação_qualidade`), pois não possui testes automatizados. Resumo dos resultados:

| Métrica | Resultado |
|---------|-----------|
| **Nota geral** | 🟡 **B** |
| Total de problemas | 171 |
| 🔴 Problemas de segurança | 12 |
| 🟠 Erros ou bugs | 143 |
| 🔵 Estilo / manutenibilidade | 16 |
| Duplicação de código | 43% |
| Cobertura de testes | 0% |

📄 **Relatório completo:** [Avaliação de Qualidade — Codacy](./Avaliação-Codacy.docx.pdf)

---

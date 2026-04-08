# Projeto: Pomodoro Timer com Flutter

## Descrição

Este projeto é um aplicativo desenvolvido em Flutter que implementa a técnica Pomodoro para gerenciamento de tempo. O usuário pode iniciar um cronômetro regressivo, definir a duração do ciclo e alternar entre tema claro e escuro.

Ao final do tempo, o aplicativo fornece um alerta visual através de uma animação de piscar na tela.

---

## Funcionalidades

* Cronômetro regressivo baseado na técnica Pomodoro
* Botão para iniciar e resetar o tempo
* Seleção personalizada de tempo
* Alternância entre tema claro e escuro
* Indicador visual de progresso circular
* Alerta visual ao término do tempo

---

## Tecnologias Utilizadas

* Flutter
* Dart
* Biblioteca `percent_indicator`

---

## Estrutura do Projeto

```id="a7x2pd"
📁 projeto
└── main.dart
```

---

## Como Executar

1. Instale as dependências:

```bash id="z9k3ls"
flutter pub get
```

2. Execute o projeto:

```bash id="p4m8qn"
flutter run
```

---

## Exemplo de Uso

* Inicie o aplicativo
* Clique em "Iniciar" para começar o cronômetro
* Use "Definir Tempo" para ajustar a duração
* Ao final do tempo, a tela começará a piscar como alerta
* Toque na tela para parar o alerta

---

## Observações

* O tempo padrão é de 25 minutos
* O alerta é visual (não há som)
* O tempo pode ser ajustado em horas e minutos
* O estado do timer não persiste ao fechar o app

---

## Possíveis Melhorias

* Adicionar alerta sonoro ao final do ciclo
* Implementar ciclos completos de Pomodoro (foco + descanso)
* Salvar estado do timer localmente
* Adicionar notificações em segundo plano
* Melhorar a interface com animações mais suaves



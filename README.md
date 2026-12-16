# Zuma Game (Console)

Jogo no estilo Zuma, jogado no terminal, feito em **C# (.NET Core 3.1)** com uma **lista circular encadeada com nó cabeça** implementada do zero, sem usar as coleções do .NET.

> 🇺🇸 English version below.

## Como funciona

- O jogo começa com uma sequência de bolas coloridas.
- A cada rodada aparece uma bola nova, e você escolhe em que posição da sequência ela entra.
- Quando 3 ou 4 bolas da mesma cor ficam juntas, elas são removidas.
- O jogo acaba quando a sequência fica vazia.

![Exemplo](https://user-images.githubusercontent.com/52250904/111881197-31468a80-898e-11eb-8aad-0137d48652b1.PNG)

## Estrutura de dados

Toda a lógica está em `Game/Lista.cs`:
- `Elemento`: o nó, que guarda a cor e o ponteiro `Prox`.
- `Lista`: a lista circular com nó cabeça, com inserção no fim e em posição arbitrária (`InserirPos`), remoção por índice (`RetirarItem`) e detecção e remoção de sequências da mesma cor (`RetirarSeq`).

Foi um trabalho da disciplina de Algoritmos e Estruturas de Dados. A versão com interface gráfica está em [Zuma-WinForms](https://github.com/CesarOncala/Zuma-WinForms).

## Tecnologias

C# · .NET Core 3.1 · Aplicação de console · Lista circular encadeada

## Como rodar

```powershell
cd Game
dotnet run
```

Ou abra `Game.sln` no Visual Studio. O projeto usa .NET Core 3.1. Em SDKs mais novos, troque o `TargetFramework` do `Game.csproj` (por exemplo, para `net8.0`).

---

## 🇺🇸 English

A console Zuma-style game in **C#**, built on a hand-written **circular linked list with a head node**. Each turn you choose where to insert a new colored ball, and runs of 3 or 4 balls of the same color are removed. The game ends when the list is empty. Run it with `dotnet run` inside `Game/`. A GUI version lives in [Zuma-WinForms](https://github.com/CesarOncala/Zuma-WinForms).

# Laboratórios de POO (OOP lab 2026)

Coletânea de laboratórios da disciplina «Programação Orientada a Objetos» em C++. Todos os trabalhos são reunidos em um único aplicativo de console, `oop_labs.exe`, com menu de seleção de tarefas.

## Funcionalidades

- Classes, construtores e destrutores (classe `VECTOR`)
- Ponteiros: lista encadeada de caracteres e remoção de cada n-ésimo elemento
- Criação dinâmica de objetos e arrays (MDC e MMC de arrays)
- Herança, classe abstrata e funções virtuais (`dynamic_cast`)
- Sobrecarga de funções e de operadores (`+`, `[]`, `++`, `=` por cópia e por movimento)
- Templates de classes e `print` com template variádico
- Entrada e saída por fluxos (`<<` e `>>`), manipulador próprio e gravação em arquivo
- Escolha do laboratório e retorno ao menu geral

## Stack tecnológica

- Linguagem: C++17
- Compilador: Microsoft Visual C++ (MSVC)
- Sistema de build: CMake 3.20 ou superior, compatível com o Visual Studio instalado
- Plataforma: Windows 10/11, x64
- Trabalho com o console: Windows API (apenas no Lab 2, para a codificação do console)
- Verificação automática do build: GitHub Actions

## Compilação e execução do projeto

### 1. Baixar o repositório

Na página do repositório, clique em **Code → Download ZIP** e extraia o arquivo. Na pasta raiz devem estar `build.bat`, `CMakeLists.txt` e a pasta `src`.

### 2. Instalar as ferramentas de compilação

Instale o Visual Studio 2022 ou mais recente, ou o Build Tools da versão correspondente. No Visual Studio Installer, selecione a carga de trabalho «Desenvolvimento para desktop com C++» e os componentes:

- MSVC para compilação de aplicativos x64
- Windows SDK
- Ferramentas C++ CMake para Windows

### 3. Compilar o aplicativo

Clique duas vezes em `build.bat`. Ele encontrará as ferramentas automaticamente, compilará todos os trabalhos e colocará o `oop_labs.exe` na pasta raiz, ao lado do `build.bat`.

A janela permanecerá aberta para que você possa ler o resultado ou o erro. Em uma nova compilação, o executável é atualizado; antes disso, feche o aplicativo em execução.

Para iniciar a compilação pelo PowerShell:

```
.\build.bat
```

Para compilar sem esperar o pressionamento de uma tecla:

```
.\build.bat --no-pause
```

### 4. Executar o aplicativo

Clique duas vezes em `oop_labs.exe` ou execute, a partir da pasta do projeto:

```
.\oop_labs.exe
```

Digite o número do item do menu e pressione Enter. Após a execução da tarefa, o programa volta ao menu. Para sair, digite `0`.

## Laboratórios

| Trabalho | Tema | Detalhes | Item do menu |
|---|---|---|---|
| Lab 1 | Classes, construtores e destrutores | Classe `VECTOR`, variante 29 (métodos 3, 6, 10 e 12) | 1 |
| Lab 2 | Ponteiros | Lista encadeada de caracteres; remove cada n-ésimo símbolo | 2 |
| Lab 3 | Objetos dinâmicos | MDC de dois arrays e troca dos resultados com `swap` | 3 |
| Lab 3a | Objeto dinâmico | MMC de um array de números naturais | 4 |
| Lab 4 | Herança e funções virtuais | `AbstractVector`, `VECTOR`, `NamedVector` e `dynamic_cast` | 5 |
| Lab 5 | Sobrecarga de funções e operadores | `Set`, `Add`, `Norm`, `Print`, `+`, `[]`, `++`, `=` | 6 |
| Lab 6 | Templates de classes | `IntArray` e `Array<T>` (int, float, double) | 7 |
| Lab 6b | Templates e `print` variádico | Validação de entrada e `print` com vários tipos | 8 |
| Lab 7 | Fluxos de entrada e saída | `<<` e `>>` na classe `VECTOR`; variante 2; grava `saida.txt` | 9 |
| Lab 7a | Manipulador próprio e classe `volues` | `manip`, setter e getter com `tuple`; grava `saida.txt` | 10 |

## Estrutura do projeto

```
oop-labs/
├── src/                      # Código do aplicativo geral
│   ├── main.cpp              # Menu principal
│   ├── labs.h                # Declarações das funções run()
│   ├── lab1.cpp              # Lab 1
│   ├── lab2.cpp              # Lab 2 (cp1251)
│   ├── lab2_charlist.h       # Lista de caracteres do Lab 2 (cp1251)
│   ├── lab3.cpp              # Lab 3
│   ├── lab3_arraygcd.h
│   ├── lab3a.cpp             # Lab 3a
│   ├── lab3a_arraylcm.h
│   ├── lab4.cpp              # Lab 4
│   ├── lab4_vectors.h
│   ├── lab5.cpp              # Lab 5
│   ├── lab5_vector.h
│   ├── lab6.cpp              # Lab 6
│   ├── lab6_array.h
│   ├── lab6b.cpp             # Lab 6b
│   ├── lab6b_array.h
│   ├── lab7.cpp              # Lab 7
│   ├── lab7_vector.h
│   ├── lab7a.cpp             # Lab 7a
│   └── lab7a_vector.h
├── original/                 # Listagens originais dos relatórios
├── .github/workflows/        # Verificação do build no GitHub
├── .gitignore
├── CMakeLists.txt
├── build.bat                 # Compilação automática
└── README.md
```

Após a compilação, aparecem a pasta `build` e o arquivo `oop_labs.exe` na raiz do projeto. Ambos são excluídos do Git.

## Particularidades de funcionamento

- Em números reais, use o ponto como separador decimal.
- No Lab 6b, os números `float` devem ser digitados com o sufixo `f` (por exemplo, `2.4f`); `double` e `int` não levam sufixo.
- Nos Labs 3 e 3a, o tamanho do array deve ser maior que 10 e cada elemento deve ser um número natural (maior que 0).
- Nos Labs 5, 6, 7 e 7a, os vetores têm no máximo 200 componentes.
- O Lab 2 usa texto em russo (codificação Windows-1251). Execute o programa em uma janela normal do Prompt de Comando ou do Terminal do Windows.
- Os Labs 7 e 7a salvam o resultado em `saida.txt` na pasta atual de execução. Ao repetir a tarefa, o arquivo é sobrescrito.
- Uma entrada incorreta em alguns laboratórios interrompe a tarefa atual e volta ao menu.
- As listagens originais estão salvas em `original/`. No aplicativo geral, as funções `main()` isoladas foram substituídas por funções `run()`, e as classes com o mesmo nome foram separadas em namespaces (`lab1`, `lab3`, `lab4`...). Os algoritmos dos laboratórios foram mantidos.

## Verificação do build

Ao enviar alterações ao GitHub ou criar um pull request, o workflow **Build C++ labs** verifica automaticamente o build do projeto no Windows. O resultado fica disponível na aba **Actions** do repositório.

## Autor

Diovanda Helder Francisco

Студент ТулГУ, группа 220441


  GitHub: diovandafrancisco694-tech

  E-mail: diovandafrancisco694@gmail.com

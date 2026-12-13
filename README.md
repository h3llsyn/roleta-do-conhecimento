<div align="center">

# 🎡 Roleta do Conhecimento

**Um giro, um assunto novo, um mundo de conhecimento.**

Plataforma pessoal de aprendizado gamificado: sorteie um tema, pesquise contra o relógio e ensine com suas próprias palavras.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-nenhuma-7c3aed)
![Feito com IA](https://img.shields.io/badge/gerado%20com-IA-2563eb)

<img src="docs/inicio.png" alt="Tela inicial com a roleta, as estatísticas e os últimos assuntos sorteados (dados de exemplo)" width="820">

</div>

## 💡 Sobre o projeto

É fácil estudar só o que já desperta curiosidade. A Roleta do Conhecimento faz o contrário: escolhe o assunto por você e propõe um ciclo curto para treinar **pesquisa, interpretação, raciocínio, memória e apresentação oral**.

## 🔄 Como funciona

```mermaid
flowchart LR
    A[🎡 Girar] --> B[⚙️ Preparar]
    B --> C[🔎 Pesquisar]
    C --> D[🎤 Ensinar]
    D --> E[📝 Avaliar]
    E --> F[📈 Acompanhar]
```

1. **Girar:** a roleta revela uma categoria e um assunto específico, com nível de dificuldade.
2. **Preparar:** escolha o tempo de pesquisa e de apresentação.
3. **Pesquisar:** com cronômetro, anotações, fontes e um roteiro de seis perguntas.
4. **Ensinar:** explique o tema como se fosse para uma turma, com a opção de esconder as anotações e de gravar a voz.
5. **Avaliar:** dê notas a si mesmo em seis critérios e registre o que aprendeu.
6. **Acompanhar:** veja histórico, estatísticas e sequência de dias, e pratique um assunto de novo para comparar.

<div align="center">
<img src="docs/pesquisa.png" alt="Etapa de pesquisa no modo escuro, com cronômetro, anotações e perguntas-guia" width="820">
</div>

## ✨ Funcionalidades

| | |
|---|---|
| 🎯 **324 assuntos** | 28 categorias, de ciência e história a moda, cultura pop e temas estilo TCC, em três níveis de dificuldade |
| 🔁 **Sem repetição** | A roleta só repete um tema depois que os disponíveis no filtro saírem |
| 🎁 **Desafio surpresa** | Uma missão secreta aparece na hora de apresentar |
| ⏱️ **Cronômetros** | Iniciar, pausar, reiniciar e aviso sonoro no fim |
| 🎙️ **Gravação de voz** | Várias gravações por desafio, para ouvir antes de se avaliar e depois |
| 🤖 **Parecer de IA (opcional)** | Envie a gravação ao Gemini e compare com a sua autoavaliação |
| 🧭 **Roteiro de pesquisa** | Seis perguntas com dicas e buscas prontas |
| 📈 **Evolução por assunto** | Pratique o mesmo tema de novo e compare notas e gravações |
| 📚 **Histórico** | Busca, consulta de anotações e notas antigas |
| ⭐ **Interesses** | Lista de temas para aprofundar depois |
| 🌓 **Modo claro e escuro** | Layout para computador e celular |
| 💾 **Backup** | Exportação e importação dos seus dados em JSON |

<details>
<summary><b>🗂️ Ver as 28 categorias</b></summary>

Ciência e Física · Biologia e Corpo Humano · Psicologia e Comportamento · História Mundial · História do Brasil · Geografia e Culturas · Astronomia e Universo · Tecnologia e Inteligência Artificial · Economia e Dinheiro · Política e Sociedade · Filosofia e Pensamento · Artes, Música e Literatura · Arquitetura e Engenharia · Direito e Cidadania · Saúde e Bem-estar · Animais e Natureza · Mistérios e Curiosidades · Invenções e Descobertas · Conhecimentos Gerais e Cotidianos · Temas Surpresa · Teorias que Explicam o Mundo · Causa e Efeito (estilo TCC) · Moda · Beleza · Entretenimento e Cultura Pop · Em Alta · Gastronomia · Esportes

</details>

## 🚀 Como usar

Não precisa instalar nada nem configurar servidor.

**Baixando o arquivo**

1. Abra o [`index.html`](index.html) e clique em **Download raw file**.
2. Guarde em uma pasta fixa.
3. Dê dois cliques para abrir no navegador.

**Ou com Git**

```bash
git clone https://github.com/h3llsyn/roleta-do-conhecimento.git
```

Depois, abra o `index.html` da pasta criada.

## 🔒 Seus dados

Tudo é salvo no `localStorage` do seu navegador, sem cadastro. Nada é enviado a servidores, a não ser que você peça a avaliação por IA. As gravações ficam no `IndexedDB` do mesmo navegador e não entram no backup, mas podem ser baixadas uma a uma. Limpar os dados de navegação apaga o histórico, então exporte um backup em **Ajustes** de vez em quando.

## 🤖 Avaliação por IA (opcional)

1. Crie uma chave no [Google AI Studio](https://aistudio.google.com/apikey).
2. No site, abra **Ajustes → Avaliação por IA** e salve a chave.
3. Grave a apresentação, faça a autoavaliação e clique em **Avaliar com IA**.

A chave fica só no seu navegador. O áudio é enviado ao Google e, no uso gratuito, pode ser usado para melhorar os produtos deles e revisado por pessoas. Os [termos do Gemini](https://ai.google.dev/gemini-api/terms) exigem **18 anos ou mais**.

## 🛠️ Por dentro

HTML, CSS e JavaScript puros em um único arquivo. A roleta é desenhada em SVG e o alarme usa a Web Audio API.

Para adicionar assuntos, edite a lista `CATEGORIAS` no `index.html`. Cada categoria separa os temas em `f` (fácil), `i` (intermediário) e `a` (avançado).

## ⚠️ Limitações

- A avaliação por IA depende de internet e de uma chave própria, tem limites de uso e pode errar.
- A pesquisa é feita por você, com um atalho para o Google.
- A gravação exige permissão de microfone e se perde se a página for fechada antes de parar.
- O navegador pode atrasar ou bloquear o alarme com a aba em segundo plano ou a tela bloqueada.
- Testado no Chromium. Firefox, Safari e celulares reais ainda não foram testados.
- A integração com o Gemini foi testada apenas com respostas simuladas.

## 🤖 Uso de inteligência artificial

Este projeto foi **gerado com IA** (Claude, da Anthropic), a partir da ideia e dos requisitos definidos por [@h3llsyn](https://github.com/h3llsyn).

---

<div align="center">

Idealizado por **Laví** · [GitHub](https://github.com/h3llsyn)

</div>

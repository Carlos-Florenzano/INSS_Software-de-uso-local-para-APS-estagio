# INSS — Software de uso local para APS (estágio)

> **Aviso:** projeto desenvolvido durante estágio de nível superior em Ciência da Computação no INSS.  
> Este repositório é um **estudo de caso** e não constitui sistema, posicionamento ou marca oficial divulgados pelo INSS.

## Visão geral

Durante o estágio de nível superior em Ciência da Computação no INSS, atuei nas atribuições de **desenvolvimento de novas soluções** e **manutenção de sistemas e computadores** em uma Agência da Previdência Social (APS).

Como entrega, desenvolvi uma **aplicação web de uso local em HTML puro + JavaScript** para apoiar uma rotina interna da agência. A ferramenta é executada no navegador, **sem backend, sem dependências externas e sem persistência de dados** — todo o processamento acontece em memória, durante o uso.

## Por que o código-fonte e as telas não estão neste repositório

- O software é uma **ferramenta institucional de uso interno** do INSS: o código-fonte e as telas fazem parte das rotinas internas da agência e não são publicados.
- Mesmo sem armazenar dados, as **regras de negócio** e os rótulos das telas refletem o processo interno e não devem ser expostos.
- Este repositório existe como **estudo de caso**: registra o problema, a solução em alto nível, as tecnologias e os aprendizados, sem código, dados ou capturas de tela.
- Detalhes técnicos podem ser discutidos em entrevista, mediante autorização do órgão.

## O que foi desenvolvido (em alto nível)

- Aplicação web **client-side** em **HTML puro + JavaScript**, executada diretamente no navegador.
- **Sem backend e sem persistência de dados**: nenhum dado é armazenado; o processamento ocorre em memória durante a sessão de uso.
- Apoio a uma rotina interna da unidade (detalhes funcionais não divulgados por se tratarem de processo institucional).
- Interface simples e objetiva, pensada para o uso local no dia a dia da agência.

### Arquitetura (em alto nível)

```mermaid
flowchart LR
    U["Usuário (navegador)"] --> P["Página HTML local"]
    P --> J["Script JavaScript<br/>(processamento em memória)"]
    J --> R["Resultado exibido na tela"]
```

Sem servidor de aplicação, sem banco de dados e sem persistência entre sessões.

## Tecnologias e características técnicas

| Item | Descrição |
|---|---|
| Marcação e linguagem | HTML puro + JavaScript (vanilla) |
| Execução | 100% client-side, no navegador |
| Backend | Não possui |
| Persistência | Nenhuma — processamento apenas em memória |
| Dependências externas | Nenhuma |

## Meu papel

- Desenvolvimento da ferramenta: estrutura HTML, lógica em JavaScript e interface.
- Atuação nas atribuições previstas no contrato de estágio (desenvolvimento de novas soluções e manutenção de sistemas e computadores na APS).
- Entrega da solução para uso local na unidade.

## Competências demonstradas

- Desenvolvimento front-end com **HTML e JavaScript puro** (DOM, eventos e lógica no navegador).
- Tradução de uma necessidade interna em uma solução simples, leve e local.
- Autonomia e responsabilidade no ambiente público.
- Cuidado com **segurança da informação, confidencialidade e LGPD**: nenhum dado institucional divulgado e nenhum dado persistido pela ferramenta.
- Comunicação com a área usuária e aderência às normas do órgão.

## Status

Ferramenta institucional de uso interno. **Código-fonte e telas não disponíveis publicamente.**

---

*Estudo de caso publicado por Carlos Florenzano ([GitHub](https://github.com/Carlos-Florenzano)). Projeto desenvolvido no âmbito do estágio; não representa sistema oficial divulgado pelo INSS.*

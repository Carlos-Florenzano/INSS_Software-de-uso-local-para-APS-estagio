# INSS — Software de uso local para APS (estágio)

> **Aviso:** projeto desenvolvido durante estágio de nível superior em Ciência da Computação no INSS.  
> Este repositório é um **estudo de caso** e não constitui sistema, posicionamento ou marca oficial divulgados pelo INSS.

## Visão geral

Durante o estágio de nível superior em Ciência da Computação no INSS, atuei nas atribuições de **desenvolvimento de novas soluções** e **manutenção de sistemas e computadores** em uma Agência da Previdência Social (APS).

Como entrega, desenvolvi uma **aplicação web de uso local em HTML puro + JavaScript** para apoiar uma rotina interna da agência. A ferramenta é executada no navegador, **sem backend, sem dependências externas e sem persistência de dados**: processa o dado informado, exibe o resultado na própria página e remove quaisquer resquícios de dados que possam ter ficado na interface.

## Por que o código-fonte e as telas não estão neste repositório

- O software é uma **ferramenta de uso interno no INSS**: o código-fonte e as telas fazem parte das rotinas internas da agência e não são publicados.
- Mesmo sem armazenar dados, as **regras de negócio** e os rótulos das telas refletem o processo interno e não devem ser expostos.
- O uso é **controlado pelo autor**: o próprio software registra que o controle é do autor e que a distribuição interna exige autorização explícita.
- Este repositório existe como **estudo de caso**: registra o problema, a solução em alto nível, as tecnologias e os aprendizados, sem código, dados ou capturas de tela.

### O que é explicado aqui não revela a regra de negócio

Explicar **como a ferramenta é construída** (as linguagens e tecnologias que a compõem, se executa no navegador e se persiste dados) é diferente de explicar **o que ela faz** (a regra de negócio e os fluxos internos). As características técnicas descritas neste repositório não permitem reconstruir a lógica nem revelar o processo de trabalho: manter a regra de negócio e as telas em sigilo é o que preserva a integridade do sistema e a segurança das informações.

## O que foi desenvolvido (em alto nível)

- Aplicação web **client-side** em **HTML puro + JavaScript**, executada diretamente no navegador.
- **Sem backend e sem persistência de dados**: o dado é processado no navegador e o resultado é exibido na página; ao final, quaisquer resquícios de dados presentes na interface são removidos — nada é armazenado entre usos.
- Apoio a uma rotina interna da unidade (detalhes funcionais não divulgados, para preservar a regra de negócio e a segurança do sistema).
- Interface simples e objetiva, pensada para o uso local no dia a dia da agência.

### Arquitetura (em alto nível)

```mermaid
flowchart LR
    U["Usuário (navegador)"] --> P["Página HTML local"]
    P --> J["Script JavaScript<br/>(processa o dado)"]
    J --> R["Resultado exibido na página"]
    R --> L["Remoção de resquícios de dados"]
```

Sem servidor de aplicação, sem banco de dados e sem persistência entre sessões.

## Tecnologias e características técnicas

| Item | Descrição |
|---|---|
| Marcação e linguagem | HTML puro + JavaScript (vanilla) |
| Execução | 100% client-side, no navegador |
| Backend | Não possui |
| Persistência | Nenhuma — o dado é processado e exibido na página; resquícios são removidos após o uso |
| Dependências externas | Nenhuma |

## Meu papel

- Desenvolvimento da ferramenta: estrutura HTML, lógica em JavaScript e interface.
- Atuação nas atribuições previstas no contrato de estágio (desenvolvimento de novas soluções e manutenção de sistemas e computadores na APS).
- Entrega da solução para uso local na unidade.

## Competências demonstradas

- Desenvolvimento front-end com **HTML e JavaScript puro** (DOM, eventos e lógica no navegador).
- Tradução de uma necessidade interna em uma solução simples, leve e local.
- Autonomia e responsabilidade no ambiente público.
- Cuidado com **segurança da informação, confidencialidade e LGPD**: nenhum dado real do órgão é divulgado e a ferramenta não persiste dados.
- Comunicação com a área usuária e aderência às normas do órgão.

## Status

Ferramenta de uso interno. **Código-fonte e telas não disponíveis publicamente.** Uso controlado pelo autor; distribuição interna somente com autorização explícita.

---

*Estudo de caso publicado por Carlos Florenzano ([GitHub](https://github.com/Carlos-Florenzano)). Projeto desenvolvido no âmbito do estágio; não representa sistema oficial divulgado pelo INSS.*

# 🎮 Ice Games Insights — Análise de Sucesso de Games

## Sobre o Projeto
Aqui a missão é destrinchar dados de vendas de videogames para entender o que faz um jogo bombar. Gênero, plataforma, avaliações de usuários e especialistas — tudo entra no caldeirão. A ideia é usar dados até 2016 para planejar campanhas para 2017.

## 🎯 Objetivo Principal
Identificar padrões que influenciam o sucesso comercial dos jogos e montar uma análise completa: limpeza, exploração, perfis regionais e testes estatísticos.

## 📌 O Que Foi Feito

### **1. Preparação dos Dados**
- Colunas padronizadas em minúsculas.
- Conversão de tipos (datas, números, strings padronizadas).
- Tratamento de valores ausentes:
  - análise do motivo das ausências;
  - tratamento do rótulo "TBD";
  - preenchimento ou manutenção, dependendo do contexto.
- Criação da coluna **total_sales** (soma das vendas globais).

### **2. Análise Exploratória**
- Quantidade de jogos lançados por ano.
- Evolução de vendas por plataforma.
- Identificação de plataformas emergentes e em queda.
- Seleção do período relevante para modelar 2017.
- Comparação entre plataformas mais promissoras.
- Boxplots de vendas globais por plataforma.
- Impacto das avaliações de usuários e críticos nas vendas (correlações e dispersões).
- Avaliação da distribuição de vendas por gênero.

### **3. Perfis Regionais (AN, UE, JP)**
- Top 5 plataformas por região.
- Top 5 gêneros por região.
- Efeito das classificações ESRB nas vendas regionais.

### **4. Testes de Hipótese**
Hipóteses avaliadas:
- **Xbox One vs PC:** médias de avaliações de usuários são iguais?
- **Ação vs Esportes:** médias das avaliações são diferentes?

Procedimentos:
- Definição de H0 e H1.
- Escolha do alfa.
- Teste t ou Mann–Whitney, conforme distribuição.

## 🚀 Resultado Esperado
Ao final, você terá:
- uma base limpa;
- visualizações claras;
- análises completas por plataforma, região e gênero;
- recomendações práticas para identificar jogos com potencial de sucesso.

**Conclusão**

Após realização do tratamento de dados, foi possível realizar as análises por meio de filtros e criação de gráficos. Entretanto o mais importante é saber ler e entender o que os dados e os gráficos dizem para que assim possa se tomar decisões assertivas. No caso dos jogos foi possível observar diferenças de comportamento nas vendas por região e por genero. Além disso os resultados dos testes de hípoteses comprovaram as diferenças entre os jogos de XOne e PC, e Action e Sports. Sem as ferramentas estatísticas não seria possível obter esses dados.

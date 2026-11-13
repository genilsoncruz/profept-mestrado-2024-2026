# OrientaEPT

**Protocolo de Orientação Educacional e Gestão de Trajetórias na Educação
Profissional e Tecnológica**

Produto educacional desenvolvido no âmbito do Mestrado Profissional em Educação
Profissional e Tecnológica (ProfEPT), ofertado pelo Instituto Federal do Espírito
Santo (Ifes), campus Vitória.

---

## 1. O que é este produto

O OrientaEPT é um protocolo metodológico e tecnológico de apoio à gestão e à
orientação educacional na oferta de cursos técnicos de nível médio na forma
concomitante, no âmbito da parceria entre a Secretaria de Estado da Educação do
Espírito Santo (SEDU/ES) e o Ifes, instituída pelo Convênio de Cooperação Técnica
nº 164/2023.

O produto reúne dois componentes que funcionam juntos. O primeiro é o protocolo,
que define procedimentos, responsabilidades, limites de atuação e fluxos de
encaminhamento entre as instituições. O segundo é um agente de inteligência
artificial de código aberto, que orienta os usuários com base nos documentos
oficiais da parceria e nas normas educacionais que sustentam a oferta.

A pesquisa que originou o produto identificou que a integração institucional é o
eixo crítico da parceria. Alunos, professores, coordenadores, coordenação
pedagógica e gestores apontaram, cada um a seu modo, a mesma dificuldade: as
instituições não compartilham o que sabem sobre o estudante. O OrientaEPT existe
para organizar essa mediação.

### O que o produto faz

- Orienta cada público conforme suas atribuições institucionais
- Indica procedimentos, responsáveis e possibilidades de encaminhamento
- Organiza informações para reuniões e eventos de integração
- Apoia a identificação de lacunas em conhecimentos prévios
- Produz sínteses que subsidiam a decisão dos profissionais

### O que o produto não faz

- Não realiza comunicação direta entre as instituições
- Não encaminha automaticamente informações de uma instituição para outra
- Não substitui os canais formais previstos no convênio
- Não emite diagnósticos sobre estudantes
- Não classifica estudantes por desempenho ou capacidade
- Não decide sobre situação acadêmica ou administrativa
- Não substitui a avaliação pedagógica do professor

---

## 2. Para quem serve

O produto atende seis perfis operacionais, definidos a partir das atribuições
estabelecidas no Convênio 164/2023 e nos documentos normativos da oferta.

| Perfil | O que recebe |
|---|---|
| Estudante | Orientação educacional sobre organização dos estudos, identificação de dificuldades e canais de apoio |
| Professor da formação técnica | Orientação pedagógica sobre pré-requisitos, avaliações diagnósticas e recomposição de aprendizagens |
| Professor do ensino médio | Orientação sobre conhecimentos prévios e articulação entre formação geral e técnica |
| Coordenador de curso técnico | Orientação sobre organização do acompanhamento e articulação com as escolas parceiras |
| Coordenador pedagógico do ensino médio | Orientação sobre avaliações diagnósticas e encaminhamento de demandas |
| Administrador e gestor | Orientação sobre interpretação dos instrumentos normativos e organização dos mecanismos de integração |

---

## 3. Como funciona

O funcionamento é simples e não exige conhecimento técnico do usuário.

O usuário seleciona seu perfil na interface e descreve sua dúvida. O sistema busca
na base de conhecimento os trechos dos documentos oficiais pertinentes àquela
pergunta. O modelo de linguagem produz a resposta considerando apenas esses
trechos e o perfil selecionado. A resposta indica ao final qual documento foi
consultado.

Quando a pergunta não encontra correspondência na base, o sistema informa que não
há informação suficiente e recomenda procurar a coordenação do curso ou a equipe
pedagógica. Quando a pergunta excede a finalidade do protocolo, o sistema recusa
a solicitação e indica o responsável adequado.

### Duas modalidades de uso

O produto pode ser executado de duas formas, e a escolha é decisão institucional.

Na modalidade local, o modelo é executado no próprio equipamento da instituição.
Nenhuma informação sai do ambiente institucional. É a modalidade indicada para uso
com informação sensível.

Na modalidade por serviço externo, o modelo é acessado por meio de um provedor de
serviço com modelo aberto, mantendo a base de conhecimento própria. Reduz a
exigência de infraestrutura e é indicada para uso com informação pública ou
anonimizada.

---

## 4. Como instalar

### Requisitos

- Python 3.10 ou superior
- 8 GB de memória disponível para a modalidade local
- 2 GB de espaço em disco para a base de conhecimento

### Passo a passo

1. Clone o repositório:

```bash
git clone https://github.com/genilsoncruz/profept-mestrado.git
cd profept-mestrado

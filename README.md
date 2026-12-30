# ConcursoLab 6.0 — aprofundamento e provas históricas

Preparação para TJSP (Escrevente), Receita Federal (Analista-Tributário) e BACEN Auditor — Perfil 1 (Supervisão do SFN).

## Nesta versão
- 153 aulas de base ampliadas individualmente: fundamentos para iniciantes, passos, exemplos, recuperação ativa, síntese técnica, distratores e fontes. Preservadas as 30 aulas cognitivas e o banco de 692 questões autorais (372 + 320), 459 flashcards e IDs/progresso anteriores.
- 70 documentos normativos extraídos de fontes oficiais, consultados em 30/12/2026, com textos dentro do app, índice por número de artigo, busca por norma ou termo, favoritos e posição de leitura. O Tomo I das Normas da CGJ é a versão informada como atualizada até 10/12/2026; o Regimento foi extraído do PDF oficial. A captura mantém redações anteriores/anotações quando disponíveis. As listas não são promessa de exaustão de todas as normas indiretas, instruções, pronunciamentos ou atos de atualização. Confirme vigência e produção de efeitos no marco de cada edital.
- 7 provas históricas enviadas, 545 questões extraídas com identificação e alternativas, texto de página e visual do caderno, cronômetro, revisão e correção. Não inclui os PDFs originais no repositório; a associação local permanece disponível. As imagens de páginas omitem somente a margem superior que continha metadado privado de distribuição. Cadernos históricos não devem ser tratados como legislação vigente.
- Gabarito FGV Analista-Tributário 19/03/2023, tipo 1 manhã e tarde: fonte publicada em 24/04/2023 na página do concurso. A segunda página do PDF traz cabeçalho “preliminar” embora publicada no link definitivo. Questões anuladas indicadas separadamente. Para os outros cinco cadernos, a chave oficial completa não foi confirmada; o usuário pode importar o gabarito exato. Não se inventam respostas.
- 11 temas históricos — 9 ENEM (2018–2026), TJSP 2025 e FGV/RFB 2023 tarde. Planejamento, editor com salvamento local, histórico de versões, contagem e roteiro pedagógico. A revisão é autoavaliação, não nota oficial. Discursivas BACEN autorais preservadas.

## Arquivos necessários
- `index.html`: app estático e banco de aulas.
- `legislacao.json`: corpus e índice de normas.
- `provas.json`: questões e páginas em texto.
- `prova_paginas_0.json` a `prova_paginas_6.json`: visualizações de páginas dos cadernos.
- `.nojekyll`: já presente no repositório.

Hospede todos os arquivos no mesmo diretório, em GitHub Pages. O app carrega os acervos somente quando o respectivo módulo é aberto. Não exige conta, chave de API ou backend. O progresso local é mantido na mesma origem do site e entra no backup JSON; PDFs individuais ficam em IndexedDB e não entram no backup.

## Validação
Testes de regressão das versões 5.2 e 5.1 e testes da versão 6 (153 conteúdos, 70 normas, 545 itens históricos com texto, correção, preservação de rascunhos e histórico). Não equivale a auditoria jurídica exaustiva ou revisão humana independente de cada questão.

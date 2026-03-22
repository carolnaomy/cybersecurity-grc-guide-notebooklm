📘 Miniguia de Estudos: GRC e Implementação da ISO/IEC 27001:2022

Este projeto é um repositório de conhecimento prático construído através da metodologia de aprendizagem ativa com o auxílio do NotebookLM (IA).

🎯 Contexto e Objetivos
Este repositório foi criado para o desafio de projeto da DIO (Digital Innovation One). O foco escolhido foi a área de Governança, Riscos e Conformidade (GRC), especificamente a norma ISO/IEC 27001:2022.

Objetivos de Estudo:

Compreender as principais mudanças da versão 2022 da norma ISO 27001.

Estruturar um checklist de implementação de controles de segurança.

Explorar o uso do NotebookLM para realizar curadoria técnica e síntese de documentos complexos.

📚 Curadoria de Fontes
Para alimentar a inteligência artificial e gerar este guia, foram utilizadas as seguintes fontes abertas e oficiais:

ISO/IEC 27001:2022 (Visão Geral): Resumo técnico das atualizações e novos controles (A.5 ao A.8).

NIST Special Publication 800-53: Guia de controles de segurança e privacidade para sistemas de informação.

CIS Critical Security Controls v8: Guia prático de priorização de controles cibernéticos.

ENISA (European Union Agency for Cybersecurity): Relatórios sobre gestão de riscos e ameaças emergentes.

🧠 Engenharia de Prompts e "Cicatrizes"
Documentação do processo de interação com a IA para obter resultados técnicos precisos.

🧪 Evolução dos Prompts
Tentativa 1 (Genérica): "Resuma a ISO 27001 para mim."

Resultado: Resposta muito superficial, parecida com um post de blog comum.

Tentativa 2 (Contextualizada): "Atue como um Auditor Líder. Com base nos documentos fornecidos, quais são os 11 novos controles da ISO 27001:2022?"

Resultado: Resposta precisa, mas em formato de lista simples, sem explicação de aplicação.

Tentativa 3 (Refinada/Final): "Atue como um Especialista em GRC. Crie uma tabela comparativa dos controles tecnológicos (Seção A.8) e explique como cada um impacta o desenvolvimento de software seguro. Use linguagem técnica padrão ISO."

Resultado: Resposta ideal, conectando conformidade com engenharia.

🩹 Cicatrizes (Troubleshooting)
Desafio: A IA ocasionalmente misturava controles da versão 2013 com a 2022.

Solução: Adicionei uma instrução negativa ao prompt: "Ignore qualquer referência à estrutura de domínios da versão 2013 e foque exclusivamente nos 4 novos grupos de controles (Organizacionais, Pessoas, Físicos e Tecnológicos)."

📖 Miniguia de Estudo (Entrega Final)
1. Resumo Estruturado: O Coração da ISO 27001:2022
A norma é baseada no ciclo PDCA (Plan-Do-Check-Act) e foca no SGSI (Sistema de Gestão de Segurança da Informação).

Principais Mudanças: A estrutura mudou de 114 controles em 14 domínios para 93 controles em 4 grupos.

Foco em Atributos: Agora cada controle possui "hashtags" (atributos) como #Preventive, #Detective ou #Corrective, facilitando a automação em ferramentas de GRC.

2. Glossário de Conceitos Chave
Appetite for Risk (Apetite ao Risco): O nível de risco que uma organização está disposta a aceitar para atingir seus objetivos.

Asset Management (Gestão de Ativos): Identificação e proteção de ativos de informação (incluindo hardware, software e pessoas).

IAM (Identity and Access Management): Processos e tecnologias para garantir que os usuários certos tenham o acesso certo aos recursos certos.

SoA (Statement of Applicability): Documento que lista quais controles da norma foram aplicados e a justificativa para os que foram excluídos.

3. Prompts Reutilizáveis para Revisão
"Crie um cenário de incidente de segurança e peça para eu identificar quais controles da ISO 27001 falharam."

"Explique a diferença entre controle preventivo e controle detectivo com exemplos práticos de infraestrutura de nuvem."

"Gere um checklist de auditoria para o controle A.8.10 (Eliminação de Informações)."

🛠️ Ferramentas Utilizadas
NotebookLM: Curadoria e síntese de dados.

GitHub: Versionamento e portfólio.

🤝 Contato
LinkedIn: https://www.linkedin.com/in/carolinenaomy

Portfólio DIO: carolinenaomy

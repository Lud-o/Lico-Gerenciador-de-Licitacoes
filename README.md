# Lico — Gerenciador de Licitações

Aplicação web responsiva voltada para o apoio à gestão de licitações públicas de uma microempresa do comércio varejista de equipamentos e suprimentos de informática. O sistema reúne em um único lugar a consulta de editais, o acompanhamento das etapas das licitações, o controle de validade dos documentos da empresa e o histórico de participações[cite: 10].

## Funcionalidades

- **Acesso com autenticação em duas etapas:** Login por meio de e-mail, senha e código de acesso temporário (enviado por e-mail ou gerado por aplicativo autenticador)[cite: 11, 12, 14].
- **Busca de editais no PNCP:** Consulta de licitações diretamente na API do Portal Nacional de Contratações Públicas (PNCP), com filtros por palavras-chave, ano, número do processo, número do edital e situação, permitindo adicionar editais ao quadro Kanban[cite: 12, 15].
- **Quadro Kanban de acompanhamento:** Organização das licitações em cinco etapas fixas (*Em Análise*, *Preparando Proposta*, *Proposta Enviada*, *Em Disputa* e *Resultado*), com registro automático de data e hora das movimentações e possibilidade de edição de dados complementares (plataforma da disputa, data/horário e observações)[cite: 14].
- **Gestão de documentos da licitação:** Upload, visualização e remoção de arquivos vinculados a cada licitação (como editais, propostas e ordens de compra) nos formatos PDF, DOC, DOCX, XLS, XLSX, JPG ou PNG (até 20 MB)[cite: 12, 14, 21].
- **Controle de documentos da empresa:** Cadastro e acompanhamento de certidões e documentos obrigatórios com cálculo automático da situação conforme a data de validade (*Válido*, *A vencer* em até 30 dias ou *Vencido*), além de alertas visuais para documentos vencidos ou próximos do vencimento[cite: 12, 15].
- **Histórico de licitações:** Consulta de todas as licitações (ativas e arquivadas) com seus respectivos arquivos. Nenhuma licitação ou documento da empresa é excluído permanentemente do sistema[cite: 12, 14, 15].
- **Visão Geral:** Tela inicial com indicadores de licitações por etapa, alertas de documentação e lista das disputas previstas para os próximos 7 dias[cite: 12, 15].

## Autores

Projeto desenvolvido para a disciplina de **Laboratório de Modelagem de Sistemas** — Engenharia de Computação, **CEFET-MG (Campus Timóteo)**[cite: 1]:

- Luiz Fernando Alves do Prado[cite: 1]
- Kauã Ferreira Viana[cite: 1]

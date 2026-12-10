# Gestão de escala — varejo

Aplicação web para planejar, gerar, editar e validar as escalas semanais de uma loja de varejo em shopping. É um único arquivo, `index.html`, sem build nem dependências: abra no navegador.

## O que faz

Três telas, só para as vendedoras:

- **Montar escala** (tela principal): grade com vendedoras nas linhas e dias nas colunas. A cor de cada horário indica abertura, intermediário, fechamento ou dia todo. A pausa não tem horário marcado: ☕ mostra só a duração, calculada pelo tamanho do turno (mais de 6h de trabalho, 1h; de 4h a 6h, 15 min; até 4h, sem pausa). Por isso a cobertura conta o turno inteiro. Uma faixa no topo resume a semana (sem conflitos, ou quantas horas ficam abaixo do mínimo). Botões: gerar a escala, editar, trocar duas células e definir folga. Tudo é salvo automaticamente.
  - Horários editados ou trocados à mão e folgas definidas ficam fixos (📌) e são mantidos quando a escala é gerada de novo; no diálogo de edição dá para soltar um horário.
  - Uma célula com conflito mostra um “!”; ao tocar nela, o diálogo explica o motivo, inclusive regras que dependem de outros dias (domingos seguidos, 11h entre jornadas, 7 dias seguidos).
- **Preferências**: escolha um ícone (☀️ abertura, 🌤️ intermediário, 🌙 fechamento, 🏠 folga, 🔒 indisponível, 🔄 sem preferência) e toque nos dias. 🔒 é obrigatório; os outros são preferências usadas pelo gerador.
- **Cobertura mínima**: 2 vendedoras na loja, exceto nas faixas em que 1 basta. Padrão: segunda e terça das 10h às 13h30. Depois das 18h, o gerador dá prioridade à cobertura e tenta ter 3 vendedoras. Com 5 vendedoras e 2 folgas por semana, é a menor combinação testada que fecha a cobertura em todas as semanas, inclusive as de Natal e Ano-Novo. As faixas são editadas no Resultado.
- **Resultado**: horas por vendedora, folgas, aberturas, intermediários, fechamentos e domingo, além da cobertura de cada dia. O turno que cobre o domingo inteiro conta só como domingo. A tela lembra que a escala é conferida só pelas regras cadastradas e não tem aprovação jurídica.

O gerador e a conferência das regras de jornada, intervalo, repouso, domingos e cobertura mínima continuam valendo. O cadastro da gerente fica guardado, mas fora da escala e da cobertura.

## Base jurídica (verificada em 09/12/2026)

EC 141/2026, Decreto 13.173/2026, Portaria MTE 2.041/2026 (retificada em 25/11/2026), liminar do STF nas ADIs 8041/8042, CLT (arts. 58, 59, 62, 66, 67, 71, 73, 386), Lei 605/1949, Lei 10.101/2000 e OJ 410 da SDI-1 do TST.

Parte das fontes consultadas é secundária. A convenção coletiva da localidade **não** foi verificada. A validação final é de profissional habilitado ou do sindicato.

## Onde os dados ficam

- No `localStorage` do navegador.
- Publicada como artifact do Claude, também num documento privado da conta do usuário. Antes de gravar, a ferramenta confere se a conta mudou desde a última sincronização. Se houver alterações nos dois lados, pergunta qual versão manter e guarda a outra como cópia de segurança, que pode ser baixada no rodapé da tela Resultado.
- O desfazer vale só para a sessão aberta.

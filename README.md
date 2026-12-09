# Gestão de escala — varejo

Aplicação web para planejar, gerar, editar e validar as escalas semanais de uma loja de varejo em shopping. É um único arquivo, `index.html`, sem build nem dependências: abra no navegador.

## O que faz

Três telas, só para as vendedoras:

- **Montar escala** (tela principal): grade com vendedoras nas linhas e dias nas colunas, mostrando horário, intervalo e folga. Tem botões para gerar a escala automaticamente, editar horários, trocar duas células, definir folga e salvar. As folgas definidas são mantidas quando a escala é gerada de novo.
- **Preferências**: escolha um ícone (☀️ abertura, 🌤️ intermediário, 🌙 fechamento, 🏠 folga, 🔒 indisponível, 🔄 sem preferência) e toque nos dias. 🔒 é obrigatório; os outros são preferências usadas pelo gerador.
- **Resultado**: horas por vendedora, folgas, aberturas, intermediários e fechamentos, além da cobertura de cada dia.

O gerador e a conferência das regras de jornada, intervalo, repouso, domingos e cobertura mínima continuam valendo, e os conflitos aparecem com borda vermelha na grade. O cadastro da gerente fica guardado, mas fora da escala e da cobertura.

## Base jurídica (verificada em 09/12/2026)

EC 141/2026, Decreto 13.173/2026, Portaria MTE 2.041/2026 (retificada em 25/11/2026), liminar do STF nas ADIs 8041/8042, CLT (arts. 58, 59, 62, 66, 67, 71, 73, 386), Lei 605/1949, Lei 10.101/2000 e OJ 410 da SDI-1 do TST.

Parte das fontes consultadas é secundária. A convenção coletiva da localidade **não** foi verificada. A validação final é de profissional habilitado ou do sindicato.

## Onde os dados ficam

- No `localStorage` do navegador.
- Publicada como artifact do Claude, também num documento privado da conta do usuário. Antes de gravar, a ferramenta confere se a conta mudou desde a última sincronização. Se houver alterações nos dois lados, pergunta qual versão manter e guarda a outra como cópia de segurança, que pode ser exportada em Configurações.
- O desfazer vale só para a sessão aberta.

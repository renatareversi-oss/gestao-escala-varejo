# Gestão de escala — varejo

Aplicação web para planejar, gerar, editar e validar as escalas semanais de uma loja de varejo em shopping. É um único arquivo, `index.html`, sem build nem dependências: abra no navegador.

## O que faz

- **Equipe:** vendedoras e gerente com jornada contratual, mínimo operacional, jornada máxima, dias disponíveis e horários administrativos. Desativar uma pessoa não apaga o histórico.
- **Preferências:** por dia (☀️ abertura, 🌤️ intermediário, 🌙 fechamento, 🏠 folga, 🔄 flexível), ⭐ para preferência forte e 🔒 para indisponibilidade obrigatória. Os pesos são configuráveis.
- **Escala semanal:** edição por toque, trocas entre pessoas, folga fixa, turnos fixados, desfazer e refazer.
- **Gerador automático:** respeita as regras obrigatórias, depois a cobertura mínima a cada 15 min (pausas e horário administrativo não contam), a jornada mínima, as preferências e o equilíbrio de domingos, sábados, aberturas e fechamentos.
- **Validação:** cada regra tem origem (legal, coletiva, contratual, operacional, preferência), fonte, vigência e condição. Pontos controversos ficam como "a validar", com registro de quem validou. A ferramenta nunca declara a escala juridicamente aprovada.
- **Histórico:** versões com comparação e restauração. As versões salvas manualmente são preservadas no limite de 40.
- **Dados:** backup em JSON, escala em CSV e importação.

## Base jurídica (verificada em 09/12/2026)

EC 141/2026, Decreto 13.173/2026, Portaria MTE 2.041/2026 (retificada em 25/11/2026), liminar do STF nas ADIs 8041/8042, CLT (arts. 58, 59, 62, 66, 67, 71, 73, 386), Lei 605/1949, Lei 10.101/2000 e OJ 410 da SDI-1 do TST.

Parte das fontes consultadas é secundária. A convenção coletiva da localidade **não** foi verificada. A validação final é de profissional habilitado ou do sindicato.

## Onde os dados ficam

- No `localStorage` do navegador.
- Publicada como artifact do Claude, também num documento privado da conta do usuário. Antes de gravar, a ferramenta confere se a conta mudou desde a última sincronização. Se houver alterações nos dois lados, pergunta qual versão manter e guarda a outra como cópia de segurança, que pode ser exportada em Configurações.
- O desfazer vale só para a sessão aberta.

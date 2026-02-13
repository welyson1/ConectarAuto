# 🤖 Automação de Conexões LinkedIn (Via Bookmarklet)

Este projeto fornece uma ferramenta de automação "Client-Side" para facilitar o envio de conexões no LinkedIn. 

## 📂 Como Funciona
A ferramenta funciona através de um **Bookmarklet** (ou "Favorito Inteligente"). 
Tecnicamente, um bookmarklet é um pedaço de código JavaScript salvo onde normalmente ficaria uma URL. Quando você clica nele, o navegador executa esse código **no contexto da página atual**.

1.  **Sem Instalação:** Não é uma extensão do Chrome/Edge. Nada é instalado no seu sistema operacional.
2.  **Execução Local:** O código roda 100% no seu navegador, usando sua sessão de login atual.
3.  **Transparência:** O código é visível e auditável (não há "caixa preta" enviando dados para servidores externos).

## ⚖️ Contexto Legal e Termos de Uso

É importante entender a distinção entre **o que é possível fazer tecnicamente** e **o que é permitido pelos Termos de Serviço** das plataformas.

### Mitigação de risco
Embora rodar um script no seu próprio navegador não seja um crime, ele pode constituir uma **violação de contrato** com o LinkedIn.
*   **Detecção:** O LinkedIn monitora comportamentos inumanos (ex: clicar em 100 botões em 1 segundo).
*   **Mitigação deste Projeto:** Este script foi desenhado com "Humanização":
    *   **Intervalos Aleatórios:** Pausas de 2 a 4 segundos entre ações.
    *   **Limites:** Trava automática após 150 envios.
    *   **Scroll:** Simula o movimento de rolagem para carregar elementos.
*   **Consequência:** Em casos extremos, o uso excessivo de automação pode levar a restrições temporárias ou suspensão da conta.

## 🛡️ Isenção de Responsabilidade (Disclaimer)
**Esta ferramenta é fornecida para fins educacionais e de produtividade pessoal.**
O autor deste código não se responsabiliza pelo uso indevido da ferramenta ou por quaisquer sanções aplicadas pelo LinkedIn à sua conta. **Use com moderação e responsabilidade.**
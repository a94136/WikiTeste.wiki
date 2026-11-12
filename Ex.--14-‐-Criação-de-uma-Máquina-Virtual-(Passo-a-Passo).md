---
## **Criação de uma Máquina Virtual (Passo a Passo)**

### 1. Iniciar o Assistente: No painel principal do VirtualBox, clique no botão Novo (ícone azul com estrela).
### 1. Definir Nome e Sistema Operacional:
   - Nome: Ex: Ubuntu-Server-22 ou Windows-11-Lab.
   - Pasta da Máquina: Local onde os arquivos serão salvos.
   - Imagem ISO: Selecione a imagem ISO do sistema operacional que deseja instalar.
> [!NOTE]
> Dica: Marque a opção "Ignorar instalação automática" caso queira configurar manualmente a instalação do SO.

### 3. Atribuição de Hardware (Memória e CPU):
   - Memória RAM: Defina a quantidade de RAM (ex: 4096 MB / 4 GB).
   - Processadores (CPU): Defina a quantidade de núcleos de CPU (ex: 2 ou 4 núcleos), respeitando o limite físico do seu processador hospedeiro.
> [!WARNING]
> ***Nunca ultrapasse a metade da RAM física disponível.***
### 4. Armazenamento (Disco Rígido Virtual):
   - Selecione Criar um novo disco rígido virtual agora.
   - Defina o tamanho máximo (ex: 50 GB).
   - Escolha o tipo de arquivo de disco (recomenda-se VDI - VirtualBox Disk Image).
   - Escolha a alocação de espaço: Dinamicamente alocado (cresce conforme o uso) ou Tamanho fixo (melhor performance, ocupa todo o espaço imediatamente).
### 5. Revisão e Conclusão: 
   - Verifique o resumo e clique em Terminar.
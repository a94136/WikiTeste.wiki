## **Clonagem de Máquinas Virtuais**
> A clonagem permite duplicar uma VM configurada para testes rápidos ou criação de ambientes idênticos.

1. Desligue completamente a máquina virtual que deseja clonar (não pode estar em estado pausado ou salva).
1. Clique com o botão direito sobre o nome da VM no painel lateral esquerdo e selecione Clonar... (ou use o atalho Ctrl + Shift + C).
1. Nome e Caminho: Defina o nome do clone e se deseja alterar a política de endereços MAC da placa de rede.
1. Tipo de Clonagem:
   + Clonagem Completa (Full Clone): Cria uma cópia independente de todos os arquivos de disco. Ocupa mais espaço, mas a VM clonada roda sem depender da original.
   + Clonagem Vinculada (Linked Clone): Cria um clone que compartilha os arquivos de disco base com a original. Ocupa pouco espaço, mas se a VM original for apagada ou corrompida, a vinculada pode ser afetada.
1. Clique em Clonar e aguarde o processo finalizar. :shipit:
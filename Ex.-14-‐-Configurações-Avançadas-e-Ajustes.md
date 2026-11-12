**Após criar a VM, clique em Configurações (Settings) para otimizar o ambiente:**

   - Sistema > Placa-Mãe: Ative a opção Habilitar EFI (necessário para Windows 11 ou distribuições Linux modernas específicas). Na aba Processador, garanta que a opção Habilitar PAE/NX e Aceleração aninhada (Nested VT-x/AMD-V) estejam marcadas se aplicável.
   - Visor (Display): Aumente a memória de vídeo e selecione o controlador gráfico adequado (VMSVGA para Linux, VBoxSVGA para Windows).
   - Rede:
       - NAT: Ideal para acesso à internet básico (a VM fica isolada da rede local, atrás do host).
       - Placa em Modo Bridge (Bridged Adapter): Faz com que a VM apareça diretamente na sua rede física local, recebendo um IP próprio do seu roteador.
   - Pastas Compartilhadas: Permite trocar arquivos facilmente entre a máquina hospedeira e a VM (requer a instalação posterior das Guest Additions).
# contatio-monitor
Monitor externo gratuito (GitHub Actions, a cada 5 min) das rotas públicas da Contatio servidas pelo túnel do PC.
Se uma rota falhar 3 vezes seguidas, o run fica vermelho (o GitHub avisa por e-mail) e uma issue `fora-do-ar` é aberta. Quando a rota volta, a issue é fechada.
Só URLs públicas e códigos HTTP. Nenhum dado de cliente.

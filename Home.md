# Notifications Service
Essa API foi criada durante o Ignite Lab de node.js utilizando o framework NestJS, Prisma e SQLite.
A API simula um serviço de notificações que permite realizar as seguintes ações:
* cria uma nova notificação
* conta a quantidade de notificação para um recebedor por id
* retorna as notificações para um recebedor por id
* cancela uma notificação
* marca uma notificação como lida (atualiza a prop `readAt` com a data atual)
* desmarca uma notificação como lida (atualiza a prop `readAt` como `null`)

Para testar a aplicação, pode-se usar a [collection do postman](https://drive.google.com/file/d/13e5GYe-mAHMlJNHyK7BGKl_Yjx05e7ts/view?usp=sharing) 😄


# Sobre a Arquitetura
A arquitetura adotada será `Bloc` + `Repository/DataStore`, o padrão Bloc da arquitetura cobre a o que desrespeito a interações nos componentes visuais feito no aplicativo pelo usuário, interações automáticas desencadeadas na aplicação e as regras de negocio do domínio da aplicação. Quanto a parte que tange a obter/manter os dados do Aplicativo é feito pelos Repository/DataStore, ficando da seguinte forma:

# Sobre o Bloc
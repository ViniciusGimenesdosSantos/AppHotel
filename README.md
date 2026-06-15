# MauiAppHotel

Aplicativo desenvolvido em **.NET MAUI** para a disciplina de Programação para Dispositivos Móveis II da FATEC Jahu. Simula o sistema de reserva de um hotel, permitindo calcular o valor de uma hospedagem com base no tipo de suíte, quantidade de hóspedes e período de estadia, além de contar com cadastro/login de usuários.

## Funcionamento do App

O app é organizado em três telas principais, navegadas via `Navigation.PushAsync` (pilha de navegação):

### 1. Cálculo da Diária (`ContratacaoHospedagem`)
Tela inicial do app. O usuário:
- Define a quantidade de adultos e crianças usando controles `Stepper`.
- Seleciona o tipo de suíte (Super Luxo, Luxo, Single ou Crise) em um `Picker`, cada uma com valores de diária diferentes para adulto e criança.
- Seleciona as datas de check-in e check-out em `DatePicker`, com validação automática (o check-out não pode ser antes do check-in, e há um limite de até 2 meses).
- Ao clicar em **"Calcular Valor"**, os dados são empacotados em um objeto `Hospedagem` e enviados via `BindingContext` para a tela de resumo.
- Se houver um usuário logado (verificado via `SecureStorage`), seu e-mail é exibido junto com um botão **"Deslogar"**.

### 2. Resumo da Hospedagem (`HospedagemContratada`)
Exibe, via *data binding*, os dados calculados:
- Nome da suíte escolhida, quantidade de adultos/crianças, datas de check-in/check-out, número de noites (`Estadia`) e o **valor total** da hospedagem (calculado automaticamente na classe `Hospedagem`).
- Botão **"Avançar"**: se o usuário não estiver logado, direciona para a tela de Login; se já estiver logado, exibe um alerta confirmando que está pronto para pagamento.

### 3. Login e Cadastro (`Login` / `Cadastro`)
- **Cadastro**: o usuário informa nome, e-mail e senha, que são adicionados a uma lista estática de usuários (`App.lista_usuarios`).
- **Login**: valida e-mail e senha digitados contra a lista de usuários cadastrados usando LINQ (`.Any()`). Se válido, salva o e-mail do usuário logado em `SecureStorage` para persistir a sessão.

## Conteúdos novos aprendidos

- **Navegação entre páginas** com `NavigationPage`/`Navigation.PushAsync` e organização de telas na pasta `Views`.
- **Data Binding** (`BindingContext`, `{Binding Propriedade}`) para exibir dados de um objeto de modelo diretamente na interface, incluindo `StringFormat` para datas (`dd/MM/yyyy`) e valores monetários (`{0:c}`).
- Criação de **Models** (`Quarto`, `Hospedagem`, `Usuario`) com propriedades calculadas (getters que retornam valores derivados, como `Estadia` e `ValorTotal`).
- Uso de controles avançados: `Stepper`, `Picker` (com `ItemsSource` e `ItemDisplayBinding`), `DatePicker` (com `MinimumDate`/`MaximumDate` dinâmicos e evento `DateSelected`).
- **SecureStorage** para persistir e recuperar dados sensíveis (sessão do usuário) entre execuções do app.
- Uso de **LINQ** (`.Any()`) para validar credenciais de login em uma lista de objetos.
- Customização visual com `Border`, `RoundRectangle` (cantos arredondados) e fontes personalizadas (`KaushanScript`).
- Tratamento de exceções em propriedades de Model (lançando `Exception` em setters para validar dados).

## Tecnologias

- .NET 10 (MAUI)
- C# / XAML
- Plataformas suportadas: Android, iOS, MacCatalyst, Windows

## Como executar

1. Clone o repositório.
2. Abra o arquivo de solução (`.slnx`/`.sln`) no Visual Studio 2022 (ou superior) com a workload **.NET Multi-platform App UI** instalada.
3. Selecione o destino de execução (ex: Android Emulator ou Windows Machine).
4. Pressione **F5** ou clique em **Run** para compilar e executar o app.

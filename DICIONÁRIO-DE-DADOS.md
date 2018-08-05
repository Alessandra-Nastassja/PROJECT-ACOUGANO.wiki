Abaixo segue a documentação do sistema, descrevendo todos os dados necessários para a criação do mesmo:

### Fluxos de dados

**AdicionarProduto** = nomeNovoProduto + preço

**AdmCadastrado** = *mensagem usada para informar sobre o cadastro do administrador, tal como “Administrador cadastrado com sucesso”*

**AdmLogado** = *mensagem usada para informar sobre o login quando todas informações estão corretas, tal como “Seja bem-vindo”*

**CatProd** = nomeCat

**ClienteCadastrado** = *mensagem usada para informar sobre o cadastro, tal como “Cliente cadastrado com sucesso”*

**ClienteLogado** = *mensagem usada para informar sobre o login, tal como “Seja bem-vindo”*

**DadosDoAdm** = @ cpfadm + nomeadm + senhaadm + sexoadm [F/M]

**DadosDoCliente** = @cpf + NomeCliente + email + senha + {telefone} + sexo [F/M] + dataNasc

**DadosDoEndereco** = estado + CEP + cidade + rua + bairro + número + complemento + referência

**DadosDoPagamento** = [cartão/boleto]

**DadosDosProdutos** = @NomeDoProduto + quantidadeDisponivel + quantidadeDaReposição + dataRelatorio

**DadosDasVendas** = quantidadeProdutoVenda + valorTotalDasVendasRealizadas

**DisponibilidadeDoProduto** = *Sistema informa se há produto ou não no estoque*

**DisponibilidadeOpcoes** = *Sistema informa se opções estão ou não disponíveis*

**EditaProduto** = *registro que permite o usuário editar informações sobre produto e removê-lo*

**EnviaCompra** = *Cliente envia produto para o carrinho*

**EscolhaOpcoes** = *Cliente adiciona ou retira elemento do produto*

**EscolhaProduto** = *Cliente escolhe produto no catálogo*

**EscolheUsuario** = *cliente selecionado usuário a ser gerenciado*

**ItemAlterado** = *Item modificado conforme escolhas do cliente*

**MensagemLogin** = *Mensagem sobre login do cliente*

**MensagemLoginAdm** = *Mensagem sobre login do administrador*

**MensagemNovaSenha** = *Mensagem sobre senha alterada*

**NovaSenha** = senha1

**NovaSenhaAdm** = senhaadm1

**RequisitaRelatorioDeVendas** = *Empresa requisita relatório para analisar as vendas realizadas.*

**RequisitaRelatorioDeEstoque** = *Empresa necessita do relatório de estoque para observar quais produtos precisam ser repostos*

**StatusCompraFinal** = *Mensagem sobre status final da compra, tal como se o pagamento foi aprovado e também se o cupom é válido, caso o cliente queira usar um código de cupom de desconto.*

**StatusDoAdm** = *mensagem usada para informar a situação do administrador*

**StatusDoCarrinho** = *Registro usado para informar para o cliente estado do carrinho, tal como a quantidade e preço total do carrinho*

**StatusDoCliente** = *mensagem usada para informar a situação do cliente como “Cliente já cadastrado, impossível efetuar cadastro”*

**StatusDoProduto** = *mensagem usada para informar para o cliente situação do produto, tal como “Sem estoque” ou “Produto esgotado”*
**StatusDoRelatorioDeVendas** = *mensagem usada para informar a empresa sobre o relatório de vendas gerado*

**StatusDoRelatorioDeEstoque** = *mensagem usada para informar a empresa sobre o relatório de estoque gerado*

**StatusDoLogin** = *mensagem usada para informar a situação do cliente, tal como “Acesso ou senha inválida”*

**StatusLoginAdm** = *Mensagem sobre situação do login do administrador, tal como “Acesso ou senha inválida”*

**StatusNovoProduto** = *mensagem para informar sobre situação do produto adicionado, tal como “Produto adicionado ao catálogo com sucesso”*

**TerminoCompra** = *registro que contém todas as informações finais da compra*

**UsuárioExcluido** = *registro que permite administrador apagar usuário do sistema*

**QntdProd** = numeroProduto


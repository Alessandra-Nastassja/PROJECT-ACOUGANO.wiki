**ADMINISTRADORES** = {AdmCadastrado}
AdmCadastrado = *Dados do administrador*
@nomeadm + cpfadm + senhaadm + sexoadm [F/M]

**ADMINISTRADORES** = {NovaSenhaAdm}
NovaSenhaAdm = *recuperação de senha do administrador*
senhaadm1

**CLIENTES** = {ClienteCadastrado}
ClienteCadastrado = *registro que contém dados do cliente*
@cpf + NomeCliente + email + senha + {telefonefixo} + {telefonecelular} + sexo [F/M] + dataNasc

**CLIENTES** = {DadosDoCliente}
DadosDoCliente = *registro que contém dados do cliente*
senha1

**CLIENTES** = {UsuarioExcluido}
UsuárioExcluido = *registro que permite administrador apagar usuário do sistema*

**PRODUTOS** = {CatProd, EditaProduto, QntdProd}
CatProd = *define a categoria do produto*
nomeCat
EditaProduto = *registro que permite o usuário editar informações sobre produto e removê-lo*
QntdProd = *define a quantidade do produto*
numeroProduto

**VENDAS** = {TerminoCompra}
TerminoCompra = cartão + boleto + estado + CEP + cidade + rua + bairro + numero + complemento + referencia

**VENDAS** = {DadosDasVendas} 
DadosDasVendas=*registro que contém dados das vendas para compor o 
relatório* QuantidadeProdutoVendas + ValorTotal

#Adicionando um novo servidor

Para adicionar um novo servidor é necessário que você tenha os seguintes itens:

1. Schemas XSD do servidor.
1. As url de produção e homologação do provedor.
1. Endereço do WSDL de homologação e produção.
1. Manual de integração do servidor.

Todos este itens você consegue na pagina da prefeitura ou na do provedor.

#Iniciando a implementação

Para iniciar devemos criar uma pasta para o servidor dentro da pasta provider, isto mantem a organização do código.
Adicionamos uma nova classe com a seguinte nomenclatura Provider+"NomeProvedor".
Ex.: ProviderGinfes
Esta classe tem que obrigatoriamente herda da classe ProviderBase e tem que ter um constructors com os seguintes parametros.

``public ProviderGinfes(ConfiguracoesNFSe config, MunicipioNFSe municipio) : base(config, municipio)``
``{``
     ``Name = "Ginfes";``
``}``

Este constructor é usado pelo ProviderManager par gerar uma nova instancia da classe, lembre-se de passar o nome do provedor para a propriedade Name este nome é usado para gerar o path dos Schemas.
A classe provider é responsável pela geração e leituras do XML do provedor ela é composta de vários métodos virtual dos quais você precisa implementar, obrigatoriamente, você só precisa implementar os métodos suportados pelo seu provedor.

#Criando um ServiceClient

A classe ServiceClient é a classe responsável pela comunicação com o webservice do provedor dependendo do provedor esta classe pode ser unica ou pode ter varias, neste caso implementar uma interface e implementar cada classe herdando da interface, vide o provedor Ginfes.
A classe ServiceCliente também tem uma nomemclatura a ser seguida se a mesma for unica segue a seguinte nomemclaruta "NomeProvedor"+ServiceClient.

Ex.: DSFServiceClient

Se a o provedor tiver diferenças entre cidades ou entre ambientes usar a seguinte nomemclatura "NomeProvedor"+CodigoIBGE(Apenas Se tiver diferenças por município)+Ambiente(Hom/Prod)+ServiceClient. 

Ex.: GinfesHomServiceClient




# Projeto de Brute force

## Sobre

Este projeto demonstra, para fins educacionais, como funciona um teste de força bruta em um ambiente de laboratório controlado. O cenário usa máquinas virtuais próprias e vulneráveis, conectadas por uma rede isolada.

**Não execute esses testes em sistemas, contas ou redes de terceiros.** Faça as atividades apenas em máquinas que você possui ou tem autorização explícita para testar.

## Conteúdo do repositório
- `README.md`: instruções e informações do projeto.
- `scripts/`: [explique quais scripts estão aqui].
- `wordlists/`: [explique quais listas estão aqui e para que servem].
- `images/`: capturas de tela ou imagens do projeto.

## Requisitos
- [Oracle VirtualBox]
- [Kali Linux 2026.3]
- [Metasploitable2]

## Instalação
1. [Primeiro passo, intalar o VirtualBox]
2. [Segundo passo, configurar as maquinas virtuais, para o Kalli é só clicar no botão novo ja no progrma do virtualbox dar um nome a maquina e selecionar o arquivo ISO do Linux. Para o metasploitable2 é um processo parecido criar uma nova maquina mas ao inves de colocar o arquivo ISO direto nas configurações iniciais coloque na aba de disco rigido e colocar um dico rigido existente e adicionar e selecionar o arquivo do metasplotable ]
3. [Outra configuração necessaria de ambas as maquinas é na aba rede selecinar a opção host-only, para garantir que as duas maquis estejan conectadas entre elas ]
# Projeto de teste de força bruta em laboratório

## Sobre

Este projeto demonstra, para fins educacionais, como funciona um teste de força bruta em um ambiente de laboratório controlado. O cenário usa máquinas virtuais próprias e vulneráveis, conectadas por uma rede isolada.

**Não execute esses testes em sistemas, contas ou redes de terceiros.** Faça as atividades apenas em máquinas que você possui ou tem autorização explícita para testar.

## Conteúdo do repositório

- `README.md`: descrição do projeto, requisitos e orientações.
- `scripts/`: scripts usados para preparar ou executar o laboratório.
- `wordlists/`: listas de usuários e senhas de exemplo, criadas para este laboratório.
- `images/`: capturas de tela das configurações e dos resultados.

## Requisitos

- Oracle VirtualBox
- Kali Linux — indique a versão que você realmente usou
- Metasploitable 2

## Instalação

1. Instale o Oracle VirtualBox.
2. Crie uma máquina virtual para o Kali Linux e selecione o arquivo ISO durante a configuração.
3. Crie outra máquina virtual para o Metasploitable 2. Como ele normalmente é distribuído como disco virtual, selecione **usar um disco rígido virtual existente** e escolha o arquivo fornecido.
4. Nas configurações de rede das duas máquinas, selecione uma rede **Host-only**. Confira se ambas estão conectadas à mesma rede e se não estão expostas à internet.
5. Inicie as máquinas e anote os endereços IP atribuídos a cada uma.

## Como usar

1. No Kali, confirme que a máquina de laboratório responde na rede local.
2. Faça uma identificação básica dos serviços disponíveis na máquina Metasploitable 2.
3. Prepare listas pequenas de teste, contendo apenas credenciais fictícias destinadas ao laboratório.
4. Execute a demonstração de autenticação somente contra o IP da máquina Metasploitable 2, seguindo as instruções da ferramenta escolhida.
5. Registre os resultados sem incluir credenciais reais ou dados pessoais.

Substitua `[IP_DO_METASPLOITABLE]` pelo endereço da máquina de laboratório. Não use o endereço de um sistema externo.

## Limitações

- A demonstração usa listas pequenas e não representa todos os métodos de ataque.
- Os resultados dependem da configuração das máquinas e dos serviços ativos.
- O projeto é apenas para estudo em laboratório e não deve ser usado para tentar acessar sistemas de terceiros.


## Créditos e licenças
[DIO.ME, ]

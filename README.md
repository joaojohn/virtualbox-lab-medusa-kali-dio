# virtualbox-lab-medusa-kali-dio
teste de ferramesntas
# Ataque de Força Bruta com Medusa e Kali Linux

## Sobre o Projeto
[o objetivo deste laborario foi a pratica da instalação das ferramentas e fazer teste de como são as praticas e teste de como descobrir senhas fracas]

## Ambiente Utilizado
- **VirtualBox:** [serviu para um ambiente seguro e adicionar ferramentas de ataque de vulnerabilidade ]
- **Kali Linux:** [ele fez o papel de localização e ataques e foi utilizado medusa ]
- **Metasploitable 2:** [ele e uma ferramenta que simula o individuo que vai ser atacado]
- **Rede:** [ rede interna / host-only]

## Testes Realizados — DVWA (Formulário Web)
Wordlist utilizada: [foi utilizado pela ferramenta Metasploitable 2 ]
Passo a passo: [foi feito um teste de vulnerabilidade  onde descobriu o IP do alvos e nisso fez um ataque para descobrir senhas padrões  ]

##Comando utilizado
[ o comando  Kali echo -e "user\nmsfadmin\nservice" > smb_users.txt ]
echo -e "password\n123456\nwelcome123\nmsfadmin"

##Resultado observado
[apos esse teste  encontrou a senha]

##Medidas de Mitigação (Como se proteger)
[Medida 1]: [usar senhas fortes ]
[Medida 2]: [trocar de senha com frequencia]
[Medida 3]: [utilizar senha de dois fatores e bloquear ate 3 tentativas]

##Conclusão
[no laboratório na prática aprendi a manipular as maquinas para ter uma experiencia de como e um ataque e como se prevenir e como fazer um bom analise tecnico de vulnerabilidade .]

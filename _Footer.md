Dividi em partes a programação da atividade 2 contextualizada 3
## Essa é a parte 1
# Vamos iniciar o trabalho com Confocal

_**Essa parte inicial é bem delicada porque precisa de muita atenção**_

print('Vamos iniciar os trabalhos com o Confocal, você já ligou a CPU, agora siga as regras')
nome = input('Digite seu nome: ')
print("Olá %s, Você precisa ligar o RCT" %(nome))

_**Buscando utilizar, as ferramentas das aulas, busquei deixar mais interativo o programa para ligar o Confocal, no qual o usuário irá digitar seu nome, e o programa vai dialogar com ele, assim deixando mais fácil o uso do programa, dando o passo-a-passo.**_

ligado1 = input("Digite Sim, se o RCT estiver ligado: ")
print(" %s, agora você precisa ligar o Painel de Interruptores" %(nome))
cor = input('Digite a cor do Laser que você vai usar: ')
print("A cor escolhida foi  %s. Lembre-se que os Interruptores, ligam o Laser e a cor deve ser escolhida igualmente pela chave certa, cuidado!" %(cor))

_**Observe que aqui precisa-se de ter atenção, na sequência que os aparelhos devem ser ligados, porque cada um vai iniciando também softwares que irão auxiliar o programa do Confocal a inicializar corretamente**_

ligado2 = input("Digite Sim, se o Painel de Interruptores estiver ligado: ")
print(" %s, agora você precisa ligar o Joystick" %(nome))
    
ligado1 = 'RTC'
ligado2 = 'Interruptores'
ligado3 = 'Joystick'
print('Estão ligados os {0}, {1} e {2} Agora você tem que ligar o Painel  Argonio'.format(ligado1, ligado2, ligado3))

aviso1 = input('A Luz Verde do Argônio está ligada? ')
print('Quando a luz Verde acender no painel do Argônio, leva aproximadamente 5 minuto. Gire o Dosímetro lentamente até a luz ficar Vermelho. E Pare!')

simnao = input('Digite Sim quando ficar Vermelho ou  Não para ficar Verde:' )
print('%s, Aguarde...' %(simnao))

_**E aqui para finalizar a primeira parte, existe uma advertência que deve ser seguida a risca, para não danificar o Laser que será utilizado**_
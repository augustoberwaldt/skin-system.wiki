# CdU001 - Realizar Login

**Resumo**:  Caso de uso utilizado para realizar autenticação no sistema.  
**Tipo**: Concreto
**Atores**:  
 - *Primário*: Usuario  
 

## Fluxo Principal de Eventos:
P1. Ator solicita acessa pagina de login do sistema.  
P2. O sistema apresenta o formulario de login. ([IV001](./prototipos#iv001), [RNG001]   
P3. Ator preeche os dados de autenticação. ([IV001](./prototipos#iv001), [RNG001]    
P4. Ator submete o formulario.     
P5. Sistema valida os dados de formulario.    

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Falha na autenticação  
A1. Após P5, sistema verifica login invalido.    
A2  sistema redireciona para tela de login.   
A3. Sistema mostra mensagem de erro de autenticação.   
  

# Plano de teste Gerador de Informações    
   
   
Caso de teste 01:   
## Teste: testGetMaxSpeed-Descrição: Este teste verifica se o método getMaxSpeed() da classe TrafficGenerator retorna uma velocidade máxima válida.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém a velocidade máxima chamando `getMaxSpeed()`.   
- Verifica se a velocidade máxima está dentro da faixa esperada (60 a 260).   
   
```
         @Test 
     public void testGetMaxSpeed() { 
         TrafficGenerator trafficGenerator = new TrafficGenerator(); 
  
         // Obtenha a velocidade máxima da instância gerada 
         int maxSpeed = trafficGenerator.getMaxSpeed(); 
  
         // Verifique se a velocidade máxima está dentro da faixa esperada 
         assertTrue(maxSpeed >= 60 && maxSpeed <= 260); 
     
```
caso de teste 02:   
## Teste: testGetCarPlate-Descrição: Este teste verifica se o método getCarPlate() da classe TrafficGenerator retorna uma placa de carro válida.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém a placa do carro chamando `getCarPlate()`.   
- Verifica se a placa do carro corresponde ao padrão "[A-Z]{3}-[0-9]{4}".   
   
```
        @Test 
         public void testGetCarPlate() { 
                 TrafficGenerator trafficGenerator = new TrafficGenerator(); 
  
                 // Obtenha a placa do carro da instância gerada 
                 String carPlate = trafficGenerator.getCarPlate(); 
  
  
                 assertTrue(carPlate.matches("[A-Z]{3}-[0-9]{4}")); 
         }
```
## Teste: testGetCarType-Descrição: Este teste verifica se o método getCarType() da classe TrafficGenerator retorna um tipo de carro válido.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém o tipo de carro chamando `getCarType()`.   
- Verifica se o tipo de carro está dentro da faixa esperada ("hatch", "sedan", "SUV", "crossover", "pickup").   
   
```
@Test
	public void testGetCarType() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha o tipo de carro da instância gerada
		String carType = trafficGenerator.getCarType();

		// Verifique se o tipo de carro está dentro da faixa esperada
		// "hatch", "sedan", "SUV", "crossover", "pickup"
		assertTrue(carType.matches("hatch|sedan|SUV|crossover|pickup"));
	}
```
## Teste: testGetCarColor-Descrição: Este teste verifica se o método getCarColor() da classe TrafficGenerator retorna uma cor de carro válida.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém a cor do carro chamando `getCarColor()`.   
- Verifica se a cor do carro está dentro da faixa esperada ("red", "blue", "black", "white", "silver", "gray", "brown", "yellow", "green").   
   
   
```
@Test
	public void testGetCarColor() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha a cor do carro da instância gerada
		String carColor = trafficGenerator.getCarColor();

		//"red", "blue", "black", "white", "silver", "gray", "brown", "yellow", "green
		// Verifique se a cor do carro está dentro da faixa esperada
		assertTrue(carColor.matches("red|blue|black|white|silver|gray|brown|yellow|green"));
	}
```
## Teste: testGetCarBrand-Descrição: Este teste verifica se o método getCarBrand() da classe TrafficGenerator retorna uma marca de carro válida.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém a marca do carro chamando `getCarBrand()`.   
- Verifica se a marca do carro está dentro da faixa esperada ("Ford", "Toyota", "Chevrolet", "Peugeot", "Renault", "Mazda", "Lexus", "BYD", "Mitsubishi").   
   
```
@Test
	public void testGetCarBrand() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha a marca do carro da instância gerada
		String carBrand = trafficGenerator.getCarBrand();

		// Verifique se a marca do carro está dentro da faixa esperada
		// "Ford", "Toyota", "Chevrolet", "Peugeot", "Renault", "Mazda", "Lexus", "BYD", "Mitsubishi"
		assertTrue(carBrand.matches("Ford|Toyota|Chevrolet|Peugeot|Renault|Mazda|Lexus|BYD|Mitsubishi"));
	}

```
## Teste: testGetFullName-Descrição: Este teste verifica se o método getFullName() da classe TrafficGenerator retorna um nome completo válido.   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém o nome completo chamando `getFullName()`.   
- Verifica se o nome completo segue o padrão "[A-Z][a-z]+ [A-Z][a-z]+".   
   
```
@Test
	public void testGetFullName(){
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha o nome completo do proprietário do veículo da instância gerada
		String fullName = trafficGenerator.getFullName();

		// Verifique se o nome completo do proprietário do veículo está dentro da faixa esperada
		assertTrue(fullName.matches("[A-Z][a-z]+ [A-Z][a-z]+"));
	}
```
## Teste: testGetAddress-Descrição: Este teste verifica se o método getAddress() da classe TrafficGenerator retorna um endereço diferente de "Main Street, 10001, New York, NY".   
-**Passos:** - Cria uma instância da classe `TrafficGenerator`.   
- Obtém o endereço chamando `getAddress()`.   
- Verifica se o endereço é diferente de "Main Street, 10001, New York, NY".   
   
```
@Test
    public void testGetAddress() {
        TrafficGenerator trafficGenerator = new TrafficGenerator();

        // Obtenha o endereço da instância gerada
        String address = trafficGenerator.getAddress();

        assertNotEquals(address, "Main Street, 10001, New York, NY");	
    }
```
## Teste: testGetSpeed   
- **Descrição:** Este teste verifica se o método `getSpeed()` da classe `TrafficGenerator` retorna uma velocidade válida para um veículo.   
- **Passos:**   
    - Cria uma instância da classe `TrafficGenerator`.   
    - Obtém a velocidade chamando `getSpeed()`.   
    - Verifica se a velocidade está dentro da faixa esperada (0 a 260 km/h).   
   
Este teste é importante para garantir que a velocidade gerada pelo método `getSpeed()` esteja dentro de um intervalo válido para um veículo, que normalmente não deve ser negativa e deve estar dentro de limites práticos de velocidade para um veículo em uma situação real. Certificando-se de que a velocidade está dentro desse intervalo, garantimos que a geração de velocidades está coerente com a realidade.   
O método `getSpeed()` deve retornar valores numéricos que representem a velocidade de um veículo em km/h. A verificação da faixa de velocidade (`0 a 260 km/h`) garante que o método está retornando velocidades possíveis e realistas para um veículo. Este teste é uma parte importante da validação da funcionalidade do sistema de geração de tráfego.   
```
@Test
	public void testGetSpeed() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha a velocidade da instância gerada
		double speed = trafficGenerator.getSpeed();

		// Verifique se a velocidade está dentro da faixa esperada
		assertTrue(speed >= 0 && speed <= 260);
	}
```
   
## Teste: testGetDirection   
- **Descrição:** Este teste verifica se o método `getDirection()` da classe `TrafficGenerator` retorna uma direção válida.   
- **Passos:**   
    - Cria uma instância da classe `TrafficGenerator`.   
    - Obtém a direção chamando `getDirection()`.   
    - Verifica se a direção está dentro da faixa esperada ("north", "south", "east", "west").   
   
Este teste é crucial para assegurar que a direção gerada pelo método `getDirection()` esteja dentro das direções cardeais básicas (norte, sul, leste, oeste). Isso é essencial para simular o movimento dos veículos de forma realista.   
   
```

@Test
	public void testGetDirection() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha a direção da instância gerada
		String direction = trafficGenerator.getDirection();

		// Verifique se a direção está dentro da faixa esperada
		assertTrue(direction.matches("north|south|east|west"));
	}

```
## Teste: testGetStreetDirection   
- **Descrição:** Este teste verifica se o método `getStreetDirection()` da classe `TrafficGenerator` retorna uma direção de rua válida.   
- **Passos:**   
    - Cria uma instância da classe `TrafficGenerator`.   
    - Obtém a direção da rua chamando `getStreetDirection()`.   
    - Verifica se a direção da rua está dentro da faixa esperada ("north", "south", "east", "west").   
   
Este teste é fundamental para garantir que a direção da rua gerada pelo método `getStreetDirection()` esteja dentro das direções cardeais básicas (norte, sul, leste, oeste), o que é importante para a lógica de simulação do tráfego e para a representação adequada do ambiente viário.   
Esses testes garantem que as direções, tanto para os veículos quanto para as ruas, estejam dentro das direções válidas esperadas, contribuindo para a precisão e realismo da simulação de tráfego.   
   
```

@Test
	public void testGetStreetDirection() {
		TrafficGenerator trafficGenerator = new TrafficGenerator();

		// Obtenha a direção da rua da instância gerada
		String streetDirection = trafficGenerator.getStreetDirection();

		// Verifique se a direção da rua está dentro da faixa esperada
		assertTrue(streetDirection.matches("north|south|east|west"));
	}

```
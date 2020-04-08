# Trabalho Final Render Baseado em Física

## Alunos: Gustavo Menezes Henriques e Ítalo Nicácio dos Santos de Gomes Figueiredo

### 1. Introdução

O trabalho final consiste em uma imagem gerada pelo renderizador desenvolvido ao longo da disciplina, que começou desde a interseção raio-triângulo até estruturas para acelerar o render.

### 2.Desenvolvimento

A última tarefa desenvolvida era implementar a câmera pinhole e o carregador de malhas, então daí até o atual momento foram adicionados algumas funcionalidades em termos de eficiência do do render. Como por exemplo:

#### 2.1 Multi_Threads

Foi utilizado a biblioteca OpenMp do C++ para conseguir paralelizar os processos de teste de intersecções, o hardware utilizado para gerar a imagem foi um notebook DELL G5 que vem com um processador i7-9750h o que nos possibilitou utilizar 12 Threads por conta da tecnologia Hyper-threading da Intel.

#### 2.2 BVH (Bounding Volume Hierarchy)

Foi utilizado essa estrutura de dados para evitar testes desnecessários com primitivas que o raio não irá tocar o objeto, e consequentemente diminuir o tempo do render. 

![](https://uploaddeimagens.com.br/images/002/577/699/original/bvh.jpg?1586326461)

 Figura 1 - Exemplo de BVH

#### 2.3 Gamma Correction

Foi utilizado também uma técnica de compressão gama para que a cena final fique mais clara apenas alterando o fator de correção, como o efeito do exemplo a seguir:

![](https://uploaddeimagens.com.br/images/002/577/701/original/gamma_correction_example.jpg?1586326965)

Figura 2 - Exemplo do efeito de compressão gama

#### 2.4 Modelo Utilizado

O modelo utilizado para gerar a cena foi importado do site: https://free3d.com/ e foi feito algumas modificações no blender

![](https://uploaddeimagens.com.br/images/002/577/702/original/modelo_blender.png?1586327101)

Figura 3 - Modelo Utilizado para a cena.

O número de primitivas da cena foi:

![](https://uploaddeimagens.com.br/images/002/577/707/original/primitives.png?1586327933)

Figura 4 - Número de primitivas

### 3. Resultado Final

Primeiro foi realizado um teste com 1000 amostras por pixel, e a imagem foi renderizada em 30 minutos.

![](https://uploaddeimagens.com.br/images/002/577/704/original/Cena1k.jpeg?1586327460)

Figura 5 - Cena com 1k de amostras

E por último foi renderizado com 10000 amostras por pixels e a cena foi renderizada após 25 horas.

![](https://uploaddeimagens.com.br/images/002/577/703/original/CenaFinal.jpeg?1586327216)

Figura 6 - Cena com 10k de amostras

### 4. Conclusão

Tivemos alguns problemas com o tempo de renderização, pois com o aumento de 10 vezes no número de amostras aumentou absurdamente o tempo gasto. E também com os objetos da cena, onde parte de alguns objetos aparenta possuir textura(mas não tem). Desconfia-se que a demora seja algo de errado na implementação da BVH e a aparência dos objetos seja algum problema na importação. Contudo a experiência vivida durante a disciplina foi muito interessante, participar de todas as etapas da criação de um Path tracer e a partir disso gerar uma boa imagem final que recompense o esforço de toda a disciplina. 


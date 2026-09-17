# 🌀 Lorenz Chaos Visualization

### Explorando o caos por meio da matemática

Este projeto apresenta uma visualização computacional do **Sistema de Lorenz**, um modelo matemático que demonstra como sistemas determinísticos podem apresentar comportamentos complexos e sensíveis às condições iniciais.

A simulação utiliza equações diferenciais para construir uma trajetória tridimensional, revelando a estrutura conhecida como **Atrator de Lorenz**.

---

## 🧠 A Teoria do Caos

Na década de 1960, o meteorologista e matemático **Edward Lorenz** estudava modelos computacionais para a previsão do tempo. Em 1963, publicou um trabalho que ajudou a estabelecer as bases da moderna Teoria do Caos.

Durante suas pesquisas, Lorenz identificou que pequenas diferenças nas condições iniciais de um sistema poderiam produzir resultados muito diferentes ao longo do tempo. Essa sensibilidade ficou popularmente associada ao **Efeito Borboleta**: uma pequena alteração pode levar a grandes diferenças na evolução de um sistema.

O termo ganhou popularidade a partir da ideia de que uma pequena perturbação, como o bater de asas de uma borboleta, poderia estar associada a mudanças muito maiores em sistemas atmosféricos. Isso é uma metáfora para a sensibilidade às condições iniciais, não uma afirmação de que uma borboleta específica provoca necessariamente um furacão.

---

## 🔬 Fundamentos matemáticos

O Sistema de Lorenz é descrito por três equações diferenciais não lineares:

$$
\frac{dx}{dt} = \sigma(y-x)
$$

$$
\frac{dy}{dt} = x(\rho-z)-y
$$

$$
\frac{dz}{dt} = xy-\beta z
$$

As variáveis \(x\), \(y\) e \(z\) representam o estado do sistema ao longo do tempo. Os parâmetros \(\sigma\), \(\rho\) e \(\beta\) controlam sua dinâmica.

A resolução numérica dessas equações gera uma trajetória tridimensional que, para determinados parâmetros, forma o **Atrator de Lorenz**.

---

## 🦋 A visualização e a forma de borboleta

O projeto apresenta a trajetória matemática do Sistema de Lorenz em uma visualização tridimensional.

A imagem da borboleta incluída neste repositório representa uma **versão invertida da visualização**, utilizada para evidenciar a forma característica de duas regiões em torno das quais a trajetória se organiza.

Essa aparência não é uma imagem usada para gerar o sistema: ela está relacionada à geometria que emerge da evolução das equações matemáticas.

---

## 🔗 Demonstração interativa

Acesse a página para visualizar a simulação em funcionamento. Durante a experiência, você pode **aproximar e afastar o zoom** e **girar a visualização para os lados**, explorando o atrator de diferentes ângulos.

### [🚀 Explorar Lorenz Chaos Visualization](https://phsmontheiro-glitch.github.io/Lorenz_Chaos_Visualization/)


---

## 🖼️ Galeria

<p align="center">
  <img src="./assets/Lorenz.png" width="400" alt="Visualização do Atrator de Lorenz"/>
  <img src="./assets/Borboleta.png" width="400" alt="Versão invertida da visualização em forma de borboleta"/>
</p>

<p align="center">
  <em>Visualização do atrator e sua representação invertida.</em>
</p>

---

## ⚙️ Tecnologias e linguagens

- **JavaScript** — implementação da lógica e da simulação numérica.
- **p5.js** — criação e gerenciamento da visualização.
- **WebGL** — renderização gráfica tridimensional.
- **Matemática aplicada** — equações diferenciais, sistemas dinâmicos e comportamento caótico.

---

## 🎯 Objetivos

- Explorar os fundamentos dos sistemas dinâmicos e da Teoria do Caos.
- Investigar a sensibilidade às condições iniciais.
- Transformar equações matemáticas em uma visualização computacional.
- Integrar programação, matemática e computação gráfica.

---

## 👨‍💻 Autor

[Pedro Henrique Silva Monteiro](https://github.com/phsmontheiro-glitch)

---


# Parte 1: localização e suporte
### 3:
- Sejam $\Omega$ e $\tilde{\Omega}$ dois conjuntos abertos com $\tilde{\Omega} \subseteq \Omega$. Então podemos incluir $\mathcal{D}(\tilde{\Omega})$ em $\mathcal{D}({\Omega})$ simplesmente fazendo $\varphi(x) = 0$ para $x \in \Omega \backslash \tilde{\Omega}$.
- Nesse caso, se $T$ é uma distribuição em $\mathcal{D}'(\Omega)$, $T|_{\tilde{\Omega}}:\varphi \longmapsto \langle T, \varphi \rangle,\ \varphi \in \mathcal{D}(\tilde{\Omega})$ é uma distribuição em $\mathcal{D}'(\tilde \Omega)$. Essa é a **restrição** ou **localização** de $T$ a $\tilde{\Omega}$.
- Dizemos que uma distribuição se anula em um aberto se ela vale zero para qualquer função teste restrita a esse aberto, ou seja, se sua restrição é identicamente nula.
### 4:
- (Prop. 1) Se $f$ é contínua, $f$ se anula em um aberto $\tilde \Omega \in \Omega$ sse $T_f$ se anula nele 
	- Ida: se $f(x) = 0$ em $\tilde{\Omega}$, $$\langle T_{f},  \varphi \rangle = \int \underbrace{ f(x) }_{ =0 }\varphi(x)\ \text{d}x = 0$$ para todo $\varphi \in \mathcal{D}(\tilde{\Omega})$.
	- Volta: Suponha que $T_{f}$ se anula em $\tilde\Omega$.
	- Mostraremos que para qualquer ponto $x \in \tilde{\Omega}$ e $\varepsilon >0$, $|f(x)|\leq\varepsilon$.
	- Como $f$ é contínua, existe $\delta>0$ tal que $B_{x}(\delta) \subseteq   \tilde{\Omega}$ e $|f(x) - f(y)| \leq \varepsilon$ para $y \in B_{x}(\delta)$.
	- Escolha uma função teste $\varphi$ tal que $\varphi\geq0$, $\int \varphi(y) \text{ d}y = 1$ e $\text{supp }\varphi \subseteq B_{x}(\delta)$. Então:
	$$\begin{align}
|f(x)| &= \left|f(x) \int \varphi(y) \text{ d}y \right| \\
&= \left| \int f(y)\varphi(y) \text{ d}x +  \int (f(x) -f(y)) \varphi(y) \text{ d}y \right | \\
&\leq \underbrace{ \langle T_{f}, \varphi \rangle }_{ =0 } +  \int |f(x) -f(y)| \varphi(y) \text{ d}y  \\
& \leq \underbrace{ \sup _{y \in B_{\varepsilon}(x)} |f(x) -f(y)| }_{ \leq\varepsilon } \cdot \underbrace{ \int \varphi(y) \text{ d}y  }_{ =1 } \\
& \leq\varepsilon 
\end{align}$$

- Corolário: se $T$ é regular em $\tilde{\Omega}$ (i.e. possui $f$ tal que $T = T_{f}$ em $\tilde{\Omega}$), então $T$ determina $f$ completamente.
	- Suponha que existem $f$ e $g$ contínuas com $T_{f} = T_{g}$. Nesse caso, $f-g$ é uma função contínua e $$ \begin{align}
\langle T_{f-g}, \varphi \rangle &= \int(f-g)(x) \cdot\varphi (x) \text{ d}x  \\
&= \int (f(x) - g(x)) \cdot \varphi(x) \text{ d}x \\
&= \int f(x) \varphi(x) \text{ d}x - \int g(x)\varphi(x) \text{ dx} \\
&= \langle T_{f}, \varphi \rangle - \langle T_{g}, \varphi \rangle  = 0
\end{align}$$ pois $T_{f} = T_{g}$. Então, pelo teorema anterior, $f-g = 0 \implies f=g$.
### 5
- Partições da unidade:
	- se $\Omega$ é um conjunto e $(X_{i})_{i \in I}$ são abertos que recobrem $\Omega$ de forma localmente finita (i.e. cada ponto de $\Omega$ possui uma vizinhança que intersecta apenas finitos $X_{i}$), então existem funções $(\psi_{i})_{i \in I}$ tais que $$\psi_{i} \in \mathcal{C}^{\infty}_{c}(X_{i}) \\ 0 \leq \psi_{i} \leq 1 \\ \sum \psi_{i} = 1$$
	- Esse conjunto de funções é chamado **partição da unidade subordinada à cobertura $(X_{i})$**.
	- Para qualquer cobertura localmente finita de $\Omega$, existe partição da unidade subordinada a ela .
	- Partições da unidade nos permitem localizar uma distribuição a cada conjunto de um recobrimento e depois reconstituir a distribuição original através da linearidade das distribuições: $$\langle T, \varphi \rangle = \left\langle  T, \underbrace{ \sum \psi_{i} }_{ =1 } \varphi  \right\rangle  = \sum \langle T, \psi_{i} \varphi \rangle $$
### 6
- (Prop. 2) Se $T$ é regular em cada aberto de uma cobertura $(X_{i})_{i \in I}$ de $\tilde{ \Omega}$, então $T$ é regular em $\tilde{\Omega}$.
	- Se $(X_{i})$ não é localmente finito, podemos substituir por um refinamento localmente finito sem perda de generalidade, pois uma distribuição regular num conjunto é também regular em seus subconjuntos.
	- $T$ é regular em cada $X_{i}$, então para cada $X_{i}$ existe $f_{i}$ tal que $T|_{X_{i}} = T_{f_{i}}$.
	- (Explicar com conjuntos:)
	- Nesse caso, deve ocorrer $T_{f_{i}}|_{X_{i} \cap X_{j}} = T|_{X_{i} \cap X_{j}} = T_{f_{j}}|_{X_{i} \cap X_{j}}$.
	- Então, segundo o corolário da prop 1, $f_{i} = f_{j}$ em $X_{i} \cap X_{j}$.
	- Dessa maneira, como não há ambiguidade, existe $f \in \mathcal{E}(\tilde\Omega)$ tal que $f|_{X_{i}} = f_{i}$ em cada $X_{i}$.
	- Agora, basta mostrar que $T_{f} = T$. Faremos isso usando uma partição da unidade.
	- Seja $\varphi \in \mathcal{D}(\tilde  \Omega)$. Para cada $x \in \text{supp }\varphi$ existe uma vizinhança aberta $X_{x} \subseteq  \tilde{\Omega}$ de $x$ e um subconjunto finito $I_{x} \subseteq I$ tal que $X_{i} \cap X_{x} = \varnothing$ se $i \not\in I_{x}$.
	- Como $\text{supp }\varphi$ é compacto, a cobertura $(X_{x})_{x \in \text{supp }\varphi}$ possui subcobertura finita $(X_{x(k)})_{k=1,\dots, n}$.
	- Seja $(\psi_{i})$ uma partição da unidade subordinada a $X_{i}$.
	- Seja $I_{0} = \bigcup I_{x(k)}$ e $X_{0} = \bigcup X_{x(k)}$.
	- $X_{0}$ é um aberto por ser união de abertos e contém $\text{supp }\varphi$.
	- (Explicar com conjuntos:)
	- Além disso, se $i \not\in I_{0}$, então $X_{i} \cap X_{0} = \varnothing$ e, portanto, $\psi_{i} \varphi = 0$.
	- Nesse caso, $$\varphi = \sum_{i \in I} \psi_{i}\varphi = \sum_{i \in I_{0}} \psi_{i}\varphi \ (*)$$
	- Agora, $T$ é regular em cada $X_{i}$ com $i \in I_{0}$, então $$\langle T - T_f, \varphi \rangle = \sum_{i \in I_{0}} \langle T-T_{f}, \psi_{i} \varphi  \rangle = 0$$
	- Em suma, não sabiamos se $T$ era regular no suporte todo mas sabemos que o é em cada $X_{i}$. Bastava reduzir a cobertura até que a troca $(*)$ pudesse ser feita.
	- Tomando $T = T_{f}$ com $f=0$, mostramos que $T$ se anular em cada aberto implica que $T$ se anula na união dos abertos.
### 7
- (Def) Nesse caso, existe um maior aberto no qual $T$ se anula. O complemento desse aberto é chamado **suporte** de $T$. Analogamente, existe um maior aberto no qual $T$ é regular. O complemento desse aberto é chamado **suporte singular** de $T$.
### 8
- (Prop. 3) Uma distribuição é nula sse tem suporte vazio e é regular sse tem suporte singular vazio.
- (Prop 4) Como corolário da 1: para toda função contínua $f$, $\text{supp } T_{f} = \text{supp } f$ e $\text{sing supp } T_{f} = \text{sing supp }f$ onde $\text{sing supp }f$ é o complemento do maior aberto em que $f$ é $\mathcal{C}^\infty$.
	- (a) Seja $f$ uma função contínua e $T_{f}$ a distribuição correspondente. Se $T_{f} = 0$ numa região aberta $S$, pela proposição 3.15, $f=0$ nessa mesma região e, portanto, $S \subseteq (\text{supp }f)^C$. Uma vez que $(\text{supp }T)^C$ é a união de todas as regiões abertas $S$ onde $T_{f}$ se anula, $$(\text{supp }T_{f})^C \subseteq (\text{supp }f)^C \\ \implies \text{supp }f \subseteq \text{supp }T_{f}$$Analogamente, se $f=0$ numa região aberta $R$, $T_{f}=0$ nessa região e, portanto, $R \subseteq (\text{supp }T_{f})^C$ e, portanto, $$(\text{supp }f)^C \subseteq (\text{supp }T_{f})^C \\ \implies \text{supp }T_{f} \subseteq \text{supp }f$$ logo $\text{supp } T_{f} = \text{supp } f$
	- (b) Suponha agora $T_{f}$ regular numa região aberta $S$. Então existe $g \in \mathcal{C}^{\infty}(S)$ tal que $$T_{f}|_{S} = T_{g}$$ ou seja, em $S$, $T_{f-g} = 0$. Pela proposição 3.15, $f-g=0 \implies f=g$ em $S$. Como $g \in \mathcal{C}^{\infty}(S)$, concluimos que $f \in \mathcal{C}^{\infty}(S)$, logo $S \subseteq (\text{sing supp }f)^C$. Uma vez que $(\text{sing supp }T_{f})^C$  é a união dessas regiões $S$, $$(\text{sing supp }T_{f})^C \subseteq (\text{sing supp }f)^C \\ \implies \text{sing supp }f \subseteq \text{sing supp }T_{f}$$ Agora, se $f \in \mathcal{C}^{\infty}(R)$ para alguma região aberta $R$, $T_{f}|_{R} = T_{f|_{R}}$. Dessa maneira, $T_{f}$ é regular em $R$, logo $R \subseteq (\text{sing supp }T_{f})^C$. Uma vez que $(\text{sing supp }f)^C$  é a união dessas regiões $R$, $$(\text{sing supp }f)^C \subseteq (\text{sing supp }T_{f})^C \\ \implies \text{sing supp }T_{f} \subseteq \text{sing supp }f$$ logo $$\text{sing supp } T_{f} = \text{sing supp }f$$
### 9
- (Friedlander 1.4.2) Seja $T$ uma distribuição e $\varphi$ uma função teste. Suponha que $\text{supp }T \cap \text{supp }\varphi = \varnothing$. Então $\langle T, \varphi \rangle = 0$.
	- Seja $K = \text{supp }\varphi$. Como $\text{supp }T \cap \text{supp }\varphi = \varnothing$ todo ponto de $K$ tem uma vizinhança aberta onde $T = 0$. Essas vizinhanças definem uma cobertura aberta de $K$ e, por $K$ ser compacto, existe uma subcobertura finita $X_{1},\dots, X_{n}$. Seja $\psi_{1},\dots, \psi_{n}$ a partição da unidade subordinada a essa subcobertura. Então $$\langle T, \varphi \rangle = \left\langle  T, \sum \psi_{i} \varphi  \right\rangle = \sum \langle T, \psi_{i}\varphi \rangle$$ Mas $\text{supp }T \cap \text{supp }\varphi = \varnothing$, então $\langle T, \psi_{i}\varphi \rangle = 0$ para cada $i$ particular. Ou seja, $\langle T, \varphi \rangle =0$.
	- Corolário: Se $T \in \mathcal{D}'(\Omega)$ e todo $x \in \Omega$ tem uma vizinhança $\Omega_{x}$ tal que $T|_{\Omega_{x}} = 0$, então $T=0$.
		- Seja $T$ como no enunciado e $\varphi$ uma função teste qualquer. Então para cada $x \in \text{supp }\varphi$, existe $\Omega_{x}$ aberto tal que $T|_{\Omega_{x}} = 0$. Nesse caso, $\Omega_{x} \subseteq (\text{supp }T)^C$, logo $x \not\in \text{supp }T$. Ou seja, $\text{supp }T \cap \text{supp }\varphi = \varnothing$, logo, pela proposição acima, $\langle T, \varphi \rangle = 0$. Como a escolha de $\varphi$ foi arbitrária, $T=0$.
- (Friedlander 1.4.3, determinação por localização) Generalizando o acima: seja $(X_{\lambda})_{\lambda \in \Lambda}$ uma cobertura aberta de $\Omega$ e distribuições $T_{\lambda} \in \mathcal{D}'(X_{\lambda})$ e $T_{\mu} \in \mathcal{D}'(X_{\mu})$. Suponha também que sempre que ${X_{\lambda} \cap X_{\mu}} \neq \varnothing$, então  $T_{\lambda}|_{X_{\lambda} \cap X_{\mu}} = T_{\mu}|_{X_{\lambda} \cap X_{\mu}}$. Então existe uma única distribuição $T \in \mathcal{D}'(\Omega)$ tal que $T|_{X_{\lambda}} = T_{\lambda}$. Em outras palavras, uma distribuição é totalmente determinada por suas localizações.
	- Como $\text{supp }\varphi$ é compacto, existe a cobertura $(X_{\lambda})_{\lambda \in \Lambda}$ admite uma sub-cobertura finita $(X_{\lambda(i)})$, $i=1,... ,n$.
	- Seja $\psi_{1},\dots, \psi_{n}$ uma partição da unidade subordinada a essa subcobertuda. Dessa maneira, podemos escrever: $$\langle T, \varphi \rangle =  \sum_{i=1}^n\left\langle  T_{\lambda(i)},  \psi_{i}\varphi  \right\rangle $$ Essa expressão é de fato uma distribuição (se $K$ é um subconjunto compacto de $\Omega$, o teorema de Leibniz mostra que essa expressão satisfaz uma estimativa de semi-norma usando as próprias funções $\psi_{i}$).
	- Suponha agora uma outra cobertura $(X'_{\mu})_{\mu \in M}$ com distribuições associadas $T_{\mu(j)}$.
	- Ela também possui uma sub-cobertura aberta finita $X'_{1},\dots, X'_{m}$, uma partição da unidade subordinada $\psi'_{1},\dots, \psi'_{m}$, logo podemos também definir $T$ por $$\sum_{j=1}^m\left\langle  T_{\mu(j)},  \psi'_{j}\varphi  \right\rangle$$Nesse caso, $$\sum_{i=1}^n\left\langle  T_{\lambda(i)},  \psi_{i}\varphi  \right\rangle = \sum_{i=1}^n\left\langle  T_{\lambda(i)}, \sum_{j=1}^m \psi'_{j} \psi_{i}\varphi  \right\rangle \\ = \sum_{i=1}^n \sum_{j=1}^m  \left\langle  T_{\lambda(i)}, \psi'_{j} \psi_{i}\varphi  \right\rangle \\ \overset{ * }{ = } \sum_{j=1}^m \sum_{i=1}^n  \left\langle  T_{\mu(j)}, \psi'_{j} \psi_{i}\varphi  \right\rangle \\ =  \sum_{j=1}^m  \left\langle  T_{\mu(j)}, \sum_{i=1}^n\psi'_{j} \psi_{i}\varphi  \right\rangle \\ =\sum_{j=1}^m\left\langle  T_{\mu(j)},  \psi'_{j}\varphi  \right\rangle$$ onde $*$ segue da compatibilidade: "${X_{\lambda} \cap X_{\mu}} \neq \varnothing$, então  $T_{\lambda}|_{X_{\lambda} \cap X_{\mu}} = T_{\mu}|_{X_{\lambda} \cap X_{\mu}}$". 
	- Em outras palavras, pode-se realizara a troca de $T_{\lambda(i)}$ por $T_{\mu(j)}$ pois quando ${X_{\lambda} \cap X_{\mu}} \neq \varnothing$ as distribuições são iguais e quando ${X_{\lambda} \cap X_{\mu}} = \varnothing$ segue $\psi'_{j} \psi_{i}\varphi = 0$.
### 10
- Exemplos
### 11
- (Teorema de Schwartz) Se $T$ é uma distribuição com suporte $\{ 0 \}$, então existe $r\geq0$ tal que $T$ é combinação linear da função $\delta$ de Dirac e suas derivadas até ordem $r$. Note que é uma soma de FINITAS derivadas.
# Parte 2: multiplicação
### 12
- A multiplicação de distribuições por funções lisas pode ser definida simplesmente por
$$\langle Tf, \varphi \rangle  = \langle T, f\varphi \rangle $$
para distribuições regulares $T_{g}$, isso ocorre pois:
$$\langle T_{g}f, \varphi \rangle = \int [g(x)f(x)] \cdot \varphi(x)\ \text{d}x \\
= \int g(x) \cdot [f(x) \varphi(x)]\ \text{d}x = \langle T_{g}, f\varphi \rangle$$
dessa maneira, a definição é extendida para distribuições quaisquer, pois $$\langle T, f\varphi \rangle$$ é de fato uma distribuição, u2ma vez que $\varphi \mapsto f\varphi$ é uma aplicação contínua.
- Exemplos:
	- $x \cdot \text{v.p.}\frac{1}{x} = 1$
	- $x^k \cdot \text{p.f.}\frac{1}{x^k} = 1$
	- $f(x) \delta(x) = f(0) \delta(x)$ para $f \in \mathcal{E}(\Omega)$
		- $$\begin{align}
\langle f\delta, \varphi \rangle &= \langle \delta, f\varphi \rangle \\ \\
& = (f\varphi)(0) \\
& = f(0) \cdot \varphi(0) \\
& = f(0) \cdot \langle \delta, \varphi \rangle 
\end{align}$$
	- Em particular, $x \cdot \delta  = 0$
	- $f(x) \cdot \delta' = -f'(0)\varphi(0) - f(0) \varphi'(0)$
		-  $\langle \delta', \varphi \rangle = -\varphi'(0)$
		- Então $$\begin{align}
\langle f\delta', \varphi \rangle &= \langle \delta', f \varphi \rangle \\
&= -(f \varphi)'(0) \\
& = -(f'\varphi + f\varphi')(0) \\
& = -(f'(0)\varphi(0) + f(0) \varphi'(0))
\end{align}$$ 
	- Em particular, $x \cdot \delta' = -\delta$
### 13
- Uma definição geral de produtos de distribuições que seja associativa e compatível com a multiplicação usual por funções lisas é impossível.
- De fato, se fosse possível, teriamos:
$$\delta(x)\left( x \text{ v.p. } \frac{1}{x} \right) = \delta(x) \cdot 1 = \delta(x)$$
$$(\delta(x) \cdot x) \text{ v.p. } \frac{1}{x} = 0 \cdot \text{ v.p. } 
\frac{1}{x} = 0 $$ o que implicaria $\delta = 0$, uma contradição.
### 14
- (Teo: Produto de Hörmander) Apesar disso, o produto de distribuições existe quando as singularidades das duas distribuições se equilibram. Um exemplo disso é quando seus suportes singulares não se intersectam: $$S,T \in \mathcal{D}'(\Omega), \text{ sing supp }T \cap \text{ sing supp }S = \varnothing \implies ST \in \mathcal{D}'(\Omega)$$
	- Seja $A = (\text{sing supp } T)^C$ e $B = (\text{sing supp } S)^C$. Por definição de suporte singular, $T$ é regular em $A$ e $S$ é regular em $B$.
	- Note que $\{ A, B \}$ é uma cobertura de $\Omega$.
	- Escolha um refinamento localmente finito $(X_{i})_{i \in I}$ dessa cobertura, de forma que um $X_{i}$ particular está contido inteiramente em $A$ ou em $B$.
	- Seja $(\psi_{i})_{i \in I}$ uma partição da unidade subordinada a essa cobertura.
	- Para cada $i$, defina $P$ da seguinte maneira:
		- se $X_{i} \subseteq A$, tome $f$ tal que $T|_{X_{i}} = T_{f}$ e defina $P_{i} =  f_{i} \cdot S|_{X_{i}}$
		- se $X_{j} \subseteq B$, tome $g$ tal que $S|_{X_{j}} = S_{g}$ e defina $P_{j} =  g_{j} \cdot T|_{X_{j}}$
	- Agora precisamos verificar compatibilidade, ou seja, que se $X_{i} \subseteq A$ e $X_{j} \subseteq B$ e $X_{i} \cap X_{j} \neq \varnothing$, então $P_{i} = P_{j}$ em $X_{i} \cap X_{j}$.
	- Suponha $X_{i} \subseteq A$ e $X_{j} \subseteq B$.
	- Como $X_{i} \cap X_{j} \subseteq A \cap B$, $T$ e $S$ são ambas regulares nessa região.
	- Suponha $T = T_{f}$ e $S = T_{g}$. Então $$P_{i} = f \cdot S = f \cdot T_{g} = T_{fg}$$ $$P_{j} =  g \cdot T = g \cdot T_{f} = T_{fg}$$
	- Logo, as duas coincidem e há compatibilidade.
	- Dessa forma, defina globalmente: $$\langle ST, \varphi \rangle = \sum_{i \in I} \langle P_{i}, \psi_{i} \cdot \varphi|_{X_{i}} \rangle $$
	- Como $(X_{i})$ é localmente finito, apenas num número finito de elementos $X_{i}$ pode intersectar $\text{supp }\varphi$. Dessa maneira, as parcelas não-nulas da soma são finitas.
	- O que foi obtido é de fato uma distribuição pois a soma é finita, cada $P_{i}$ é distribuição e $\varphi \mapsto \psi_{i}\varphi$ é uma aplicação contínua.
	- (Canonicidade) Esse produto também é independente de escolhas, pois a lógica da definição nas intersecções garante igualdade entre escolhas diferentes de cobertura.
	- (Extensão do produto usual) Se $S$ for regular em todo $\Omega$, basta escolher a cobertura inteiramente contida em $B$. A distribuição obtida será simplesmente $T \cdot g$.
### 15
- Em resumo.....
### 16
- O produto construído aqui é um caso particular da **condição de Hormander**, que utiliza o conceito de conjunto de frente de ondas para garantir a existẽncia do produto em um caso mais geral: se $$(x, \xi) \in \text{WF}(S) \implies (x, -\xi) \not\in \text{WF}(T) $$ então existe produto $ST$.
- Ou seja, não podem existir covetores opostos associados a um mesmo ponto que pertençam a ambos conjuntos de frente de ondas $\text{WF}(T)$ e $\text{WF}(S)$.
- De fato, a propriedade fundamental de que $\pi(WF(T)) = \text{sing supp }T$ onde $\pi(x, \xi) = x$ mostra que se $(x, \xi) \in \text{WF}(S)$ e $(x, -\xi) \in \text{WF}(T)$, então $$\pi(x, \xi) \in \pi(\text{WF}(S)) \implies x \in \text{sing supp }S$$ e $$\pi(x, -\xi) \in \pi(\text{WF}(T)) \implies x \in \text{sing supp }T$$ logo $x \in \text{sing supp }T \cap \text{sing supp }S$. A contrapositiva é justamente a condição que provamos.
### 17
- Fim!
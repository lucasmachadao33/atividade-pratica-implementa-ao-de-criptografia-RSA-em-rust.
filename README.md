código funcional em Rust:



use num_bigint::{BigInt, RandBigInt, ToBigInt};
use num_traits::{One, Zero};
use rand::thread_rng;

// Função para calcular o máximo divisor comum
fn gcd(a: &BigInt, b: &BigInt) -> BigInt {
    if b.is_zero() {
        a.clone()
    } else {
        gcd(b, &(a % b))
    }
}

// Função para calcular o inverso modular
fn modinv(a: &BigInt, m: &BigInt) -> Option<BigInt> {
    let mut mn = (m.clone(), a.clone());
    let mut xy = (Zero::zero(), One::one());

    while mn.1 != Zero::zero() {
        let q = &mn.0 / &mn.1;
        mn = (mn.1.clone(), &mn.0 - &q * &mn.1);
        xy = (xy.1.clone(), &xy.0 - &q * &xy.1);
    }

    if mn.0 != One::one() {
        None
    } else {
        Some((xy.0 % m + m) % m)
    }
}

// Função para gerar números primos simples (para fins didáticos)
fn generate_prime(bits: u64) -> BigInt {
    let mut rng = thread_rng();
    loop {
        let p = rng.gen_bigint(bits);
        if is_prime(&p) {
            return p;
        }
    }
}

// Teste de primalidade simples
fn is_prime(n: &BigInt) -> bool {
    if n <= &One::one() {
        return false;
    }
    for i in 2..100 {
        if n % i == Zero::zero() {
            return false;
        }
    }
    true
}

// Geração de chaves RSA
fn generate_keys(bits: u64) -> ((BigInt, BigInt), (BigInt, BigInt)) {
    let p = generate_prime(bits);
    let q = generate_prime(bits);
    let n = &p * &q;
    let phi = (&p - 1u32) * (&q - 1u32);

    let mut e = 65537.to_bigint().unwrap(); // valor comum para e
    while gcd(&e, &phi) != One::one() {
        e += 2;
    }

    let d = modinv(&e, &phi).expect("Não foi possível calcular o inverso modular");

    ((e.clone(), n.clone()), (d, n))
}

// Criptografia: c = m^e mod n
fn encrypt(message: &BigInt, public_key: &(BigInt, BigInt)) -> BigInt {
    message.modpow(&public_key.0, &public_key.1)
}

// Descriptografia: m = c^d mod n
fn decrypt(cipher: &BigInt, private_key: &(BigInt, BigInt)) -> BigInt {
    cipher.modpow(&private_key.0, &private_key.1)
}

fn main() {
    let bits = 64; // tamanho dos primos (aumente para mais segurança)
    let (public_key, private_key) = generate_keys(bits);

    let message = 42.to_bigint().unwrap();
    let cipher = encrypt(&message, &public_key);
    let decrypted = decrypt(&cipher, &private_key);

    println!("Mensagem original: {}", message);
    println!("Mensagem criptografada: {}", cipher);
    println!("Mensagem descriptografada: {}", decrypted);
}









Os princípios matemáticos mais importantes que sustentam o RSA são:
1. O Problema da Fatoração de Números Primos
O RSA é um algoritmo baseado em problema matemático, e sua segurança deriva da dificuldade de fatorar números grandes.
• Números Primos: São utilizados dois números primos grandes e distintos (p e q). O Teorema Fundamental da Aritmética garante que todo número tem uma fatoração prima única.
• Módulo (n): O produto desses primos, n=p×q, é calculado e torna-se parte da chave pública.
• Problema Central: O desafio é que, embora seja fácil calcular n a partir de p e q, encontrar p e q a partir do n (o problema da fatoração) é computacionalmente difícil para números grandes (como 2048 bits ou mais). Não existe um algoritmo eficiente conhecido para resolver este problema no contexto da computação clássica.
2. Aritmética Modular
A aritmética modular é o conceito fundamental que permite as operações de criptografia e descriptografia.
• Definição: A aritmética modular trabalha com restos de divisão. a≡b(modn) significa que amodn=bmodn.
• Operações: As propriedades da aritmética modular permitem que operações complexas, como a exponenciação ((a 
k
 )modn), sejam calculadas eficientemente.
3. Função Totiente de Euler (φ(n))
A função Totiente de Euler é crucial na geração da chave privada.
• Definição: φ(n) representa a quantidade de números menores que n que são coprimos com n.
• Cálculo para RSA: Como n é o produto de dois primos p e q, φ(n) é calculado facilmente: φ(n)=φ(p)×φ(q)=(p−1)×(q−1).
• Segredo: φ(n) (juntamente com p e q) deve ser mantido em segredo para proteger a chave privada.
4. Teorema de Euler
Este teorema garante que a descriptografia da mensagem funcione corretamente.
• Princípio Básico: Se gcd(a,n)=1, então a 
φ(n)
 ≡1(modn).
• Corolário para RSA: O corolário fundamental usado para provar a funcionalidade do RSA é: a 
(k×φ(n)+1)
 ≡a(modn).
• Prova Matemática: A descriptografia funciona porque o expoente e×d (onde e é a chave pública e d é a privada) é congruente a 1(modφ(n)). Isso significa que e×d pode ser escrito na forma k×φ(n)+1, permitindo que a mensagem original m seja recuperada: (m 
e
 ) 
d
 ≡m 
ed
 ≡m(modn).
5. Inverso Modular
A relação entre as chaves pública e privada é definida pelo inverso modular.
• Expoentes: O expoente privado (d) é o inverso modular do expoente público (e) módulo φ(n).
• Relação: Esta relação é expressa como: e×d≡1(modφ(n)).
• Cálculo: Para encontrar d, utiliza-se o Algoritmo Euclidiano Estendido. Este algoritmo encontra coeficientes x e y tais que ax+by=gcd(a,b). No contexto do RSA, se gcd(e,φ(n))=1, o algoritmo permite encontrar d.
Otimizações e Ferramentas Matemáticas Adicionais
Para viabilizar o uso prático do RSA, são empregadas técnicas matemáticas avançadas:
• Exponenciação Modular Rápida: Conhecida como "Square-and-Multiply", este algoritmo é fundamental para viabilizar o RSA pois permite calcular eficientemente m 
e
 modn e c 
d
 modn, evitando que os números intermediários se tornem gigantescos.
• Chinese Remainder Theorem (CRT): Este teorema é usado para otimizar o processo de descriptografia. Ao invés de calcular m=c 
d
 modn, o cálculo é dividido em módulos p e q, resultando em um aumento de velocidade de cerca de 4x.





O funcionamento da criptografia RSA baseia-se em três fases principais: Geração de Chaves, Criptografia e Descriptografia, utilizando propriedades da aritmética modular e a dificuldade do problema da fatoração.
O RSA é um algoritmo de criptografia assimétrica (ou de chave pública), o que significa que utiliza duas chaves diferentes: uma pública, para criptografar, e uma privada, para descriptografar.
A seguir, destacamos o funcionamento passo a passo do algoritmo:
Fase 1: Geração de Chaves (Key Generation)
Esta fase é realizada pelo destinatário (Alice) para criar seu par de chaves.
1. Geração de Números Primos (p e q):
    ◦ Dois números primos grandes e distintos, p e q, são gerados.
    ◦ Eles devem ter tamanhos similares, geralmente cerca de metade do tamanho desejado da chave (por exemplo, 256 bits para uma chave de 512 bits).
    ◦ A segurança do RSA depende de p e q serem verdadeiramente aleatórios e de grande porte.
2. Cálculo do Módulo (n):
    ◦ O módulo n é calculado pelo produto de p e q: n=p×q.
    ◦ n se torna público e define o "tamanho" da chave. A dificuldade de fatorar n para encontrar p e q é o que protege o sistema.
3. Cálculo da Função Totiente de Euler (φ(n)):
    ◦ φ(n) é calculado usando a fórmula: φ(n)=(p−1)×(q−1).
    ◦ Este valor deve ser mantido em segredo, pois é crucial para o cálculo da chave privada.
4. Escolha do Expoente Público (e):
    ◦ É escolhido um número e tal que 1<e<φ(n).
    ◦ O valor mais comum para e é 65537 (2 
16
 +1), pois é primo e permite uma exponenciação eficiente.
    ◦ e faz parte da chave pública.
5. Cálculo do Expoente Privado (d):
    ◦ O expoente privado d é o inverso modular de e módulo φ(n).
    ◦ Isso significa que e×d deve satisfazer a congruência: e×d≡1(modφ(n)).
    ◦ d é calculado eficientemente utilizando o Algoritmo Euclidiano Estendido.
Resultado Final:
• Chave Pública: (n,e) – Compartilhada com todos.
• Chave Privada: (n,d) – Mantida em segredo pelo proprietário.

--------------------------------------------------------------------------------
Fase 2: Criptografia (Encryption)
Para que Bob envie uma mensagem m confidencial para Alice, ele usa a chave pública de Alice (n,e).
1. Pré-requisito: A mensagem original m deve ser convertida em um número tal que m<n.
2. Fórmula de Criptografia: O texto cifrado (c) é calculado usando a exponenciação modular: 
c=m 
e
 modn
3. Resultado: Bob envia o texto criptografado c para Alice.
A exponenciação modular (m 
e
 modn) é calculada de forma eficiente utilizando o algoritmo "Square-and-Multiply" ou Exponenciação Modular Rápida.

--------------------------------------------------------------------------------
Fase 3: Descriptografia (Decryption)
Alice usa sua chave privada (n,d) para recuperar a mensagem original m a partir do texto cifrado c.
1. Fórmula de Descriptografia: A mensagem original m é recuperada pelo cálculo: 
m=c 
d
 modn
2. Prova Matemática: O funcionamento desta fórmula é garantido pelo Teorema de Euler, que prova que (m 
e
 ) 
d
 ≡m(modn).
Otimização da Descriptografia
O cálculo da descriptografia é a operação mais custosa do RSA. Para acelerar este processo, é comumente utilizada a otimização baseada no Chinese Remainder Theorem (CRT), que pode tornar a descriptografia cerca de 4x mais rápida ao dividir o cálculo em módulos p e q.






A criptografia RSA (Rivest-Shamir-Adleman) é um dos sistemas de chave pública mais amplamente utilizados e maduros, e suas aplicações práticas em segurança da informação baseiam-se em sua capacidade bidirecional de fornecer tanto confidencialidade (criptografia) quanto autenticidade e integridade (assinatura digital).
A seguir, destacamos as principais aplicações práticas do RSA, conforme detalhado nas fontes:
1. Troca de Chaves Simétricas e Confidencialidade
Esta é a principal aplicação do RSA na criptografia moderna, formando a base dos sistemas híbridos.
• Criptografia Híbrida: O RSA é tipicamente utilizado para criptografar chaves simétricas.
• Limitação de Performance: O RSA é cerca de 1000x mais lento que algoritmos simétricos (como o AES). Por causa dessa limitação, ele não deve ser usado para a criptografia de dados grandes diretamente.
• Fluxo de Uso: Em um sistema híbrido, a chave pública RSA é usada para criptografar uma chave simétrica temporária (chave de sessão). Essa chave simétrica, que é muito mais rápida, é então usada para criptografar o volume de dados.
2. Assinatura Digital
O RSA é um algoritmo bidirecional, e a capacidade de assinar digitalmente é uma de suas características principais. A assinatura digital garante a autenticidade (prova que o remetente é quem diz ser) e a integridade (prova que a mensagem não foi alterada).
• Uso Recomendado: O RSA é explicitamente recomendado para assinatura digital.
• Requisito de Padding: Para garantir a segurança contra ataques de padding, a assinatura digital deve ser implementada com o esquema PSS (Probabilistic Signature Scheme).
3. Base de Protocolos de Segurança
O RSA é amplamente adotado e serve como o fundamento criptográfico para uma vasta gama de protocolos de internet.
• Protocolos Principais: O RSA é a base de muitos protocolos cruciais, incluindo HTTPS (que protege o tráfego web) e SSH (que protege conexões remotas).
Considerações Críticas para Implementação em Produção
Embora o RSA seja versátil, sua implementação segura em ambientes práticos requer a observância de certos padrões para mitigar vulnerabilidades e otimizar a performance:
• Tamanho Mínimo da Chave: Para segurança atual, é necessário usar chaves de 2048 bits ou maiores. Chaves de 1024 bits são consideradas quebradas. Chaves de 3072 bits são recomendadas para o futuro próximo (2025).
• Uso de Padding Seguro: Em implementações de produção, o uso de padding seguro é essencial para a criptografia (evitando ataques de Bleichenbacher e chosen ciphertext).
    ◦ Para Criptografia, deve-se usar o padding OAEP.
    ◦ Para Assinatura Digital, deve-se usar o padding PSS.
• Otimizações: Devido à lentidão da operação de descriptografia, é crucial usar otimizações como o Chinese Remainder Theorem (CRT), que pode acelerar a descriptografia em cerca de 4x.
• Migração Quântica: É uma limitação importante que o RSA seja vulnerável ao Algoritmo de Shor se computadores quânticos suficientemente poderosos forem construídos, sendo necessária a migração futura para criptografia pós-quântica.

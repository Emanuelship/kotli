# exercicio 1
fun main() {
    print("Digite o peso (kg): ")
    val peso = readLine()!!.toDouble()

    print("Digite a altura (cm): ")
    val alturaCm = readLine()!!.toDouble()

    // Conversão de cm para metros
    val altura = alturaCm / 100

    val imc = peso / (altura * altura)

    println("IMC: %.2f".format(imc))

    if (imc < 18.5) {
        println("Classificação: Abaixo do peso")
    } else if (imc < 25) {
        println("Classificação: Peso normal")
    } else if (imc < 30) {
        println("Classificação: Sobrepeso (acima do peso desejado)")
    } else {
        println("Classificação: Obesidade")
    }
}

# exercicio 2
fun main() {

    // ===============================
    // a) Cálculo da área do terreno
    // ===============================
    print("Informe a área do terreno em m²: ")
    val area = readLine()!!.toDouble()

    if (area < 10) {
        println("A construtora só realiza contratos a partir de 10 m².")
        return
    }

    println("Área do terreno: $area m²")

    // ===============================
    // b) Profissionais necessários
    // ===============================
    val metrosDeObra = 1                      // A partir de 10 m²
    val serventes = (area / 10).toInt() * 2   // 2 serventes a cada 10 m²
    val engenheiros = Math.ceil(area / 100).toInt() // 1 engenheiro a cada 100 m²

    // ===============================
    // c) Valor da obra (sem mão de obra)
    // ===============================
    val valorBase = (area / 10) * 4500

    print("Quantidade de quartos sem suíte: ")
    val quartosSemSuite = readLine()!!.toInt()

    print("Quantidade de quartos com suíte: ")
    val quartosComSuite = readLine()!!.toInt()

    print("Quantidade de banheiros: ")
    val banheiros = readLine()!!.toInt()

    print("Possui área de serviço? (1 = Sim / 0 = Não): ")
    val areaServico = readLine()!!.toInt()

    print("Possui piscina? (1 = Sim / 0 = Não): ")
    val piscina = readLine()!!.toInt()

    val valorQuartosSemSuite = quartosSemSuite * 12000
    val valorQuartosComSuite = quartosComSuite * 17000
    val valorBanheiros = banheiros * 5000
    val valorAreaServico = areaServico * 15000
    val valorPiscina = piscina * 27550

    val totalSemMaoDeObra =
        valorBase +
        valorQuartosSemSuite +
        valorQuartosComSuite +
        valorBanheiros +
        valorAreaServico +
        valorPiscina

    // ===============================
    // d) Custo da mão de obra
    // ===============================
    val custoMaoDeObra =
        (metrosDeObra * 3500) +
        (serventes * 1900) +
        (engenheiros * 11000)

    // ===============================
    // e) Totais e lucro
    // ===============================
    val totalComMaoDeObra = totalSemMaoDeObra + custoMaoDeObra
    val lucro = totalComMaoDeObra * 0.25
    val valorFinal = totalComMaoDeObra + lucro

    // ===============================
    // RELATÓRIO FINAL
    // ===============================
    println("\n=== RELATÓRIO DA OBRA ===")

    println("Subtotal por item:")
    println("Valor base da obra: R$ %.2f".format(valorBase))
    println("Quartos sem suíte: R$ %.2f".format(valorQuartosSemSuite))
    println("Quartos com suíte: R$ %.2f".format(valorQuartosComSuite))
    println("Banheiros: R$ %.2f".format(valorBanheiros))
    println("Área de serviço: R$ %.2f".format(valorAreaServico))
    println("Piscina: R$ %.2f".format(valorPiscina))

    println("\nTotal da obra (sem mão de obra): R$ %.2f".format(totalSemMaoDeObra))
    println("Custo da mão de obra: R$ %.2f".format(custoMaoDeObra))
    println("Total da obra (com mão de obra): R$ %.2f".format(totalComMaoDeObra))

    println("Lucro da empresa (25%): R$ %.2f".format(lucro))
    println("Valor final recebido pela empresa: R$ %.2f".format(valorFinal))
}

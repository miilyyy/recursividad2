fun contarRegresivo(n: Int) {
    if (n == 0) {
        return
    } else {
        println(n)
        contarRegresivo(n - 1)
    }
}

fun main() {
    contarRegresivo(5)

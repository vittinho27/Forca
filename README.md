# Forca
#Trabalho de Python, Forca FC


import os
import random
import unicodedata
import time

# ==========================================
#                 FORCA FC
# ==========================================

# CORES
VERDE = "\033[92m"
VERMELHO = "\033[91m"
AMARELO = "\033[93m"
AZUL = "\033[94m"
CIANO = "\033[96m"
ROXO = "\033[95m"
BRANCO = "\033[97m"
CINZA = "\033[90m"
RESET = "\033[0m"
NEGRITO = "\033[1m"


# ==========================================
#       TIMES DO BRASILEIRAO SERIE A 2026
# ==========================================

TIMES = [
    "Flamengo",
    "Palmeiras",
    "Cruzeiro",
    "Mirassol",
    "Fluminense",
    "Bahia",
    "Botafogo",
    "Sao Paulo",
    "Red Bull Bragantino",
    "Corinthians",
    "Gremio",
    "Vasco da Gama",
    "Atletico Mineiro",
    "Santos",
    "Vitoria",
    "Internacional",
    "Coritiba",
    "Athletico Paranaense",
    "Chapecoense",
    "Remo"
]


# ==========================================
#              DESENHO DA FORCA
# ==========================================

BONECO = [
r"""
       _______
       |     |
       |
       |
       |
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |
       |
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |     |
       |
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |    /|
       |
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |    /|\
       |
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |    /|\
       |    /
       |
    ___|___
""",

r"""
       _______
       |     |
       |     O
       |    /|\
       |    / \
       |
    ___|___
"""
]


# ==========================================
#             FUNCOES DO JOGO
# ==========================================

def limpar_tela():
    os.system("cls" if os.name == "nt" else "clear")


def normalizar(texto):
    texto = unicodedata.normalize("NFD", texto)

    texto = "".join(
        c for c in texto
        if unicodedata.category(c) != "Mn"
    )

    return texto.lower()


def cabecalho():
    print(f"{CIANO}╔══════════════════════════════════════════════╗{RESET}")
    print(f"{CIANO}║{ROXO}{NEGRITO}                 ⚽ FORCA FC                  {RESET}{CIANO}║{RESET}")
    print(f"{CIANO}╚══════════════════════════════════════════════╝{RESET}")


# ==========================================
#                MENU INICIAL
# ==========================================

def tela_inicial():

    limpar_tela()
    cabecalho()

    print()
    print(f"{AMARELO}       ★ BEM-VINDO AO DESAFIO DOS TIMES ★{RESET}")
    print()
    print(f"{BRANCO}    Você consegue descobrir qual é o time?{RESET}")
    print()
    print(f"{VERDE}    [1] INICIAR JOGO{RESET}")
    print(f"{CIANO}    [2] COMO JOGAR{RESET}")
    print(f"{VERMELHO}    [3] SAIR{RESET}")
    print()
    print(f"{CIANO}╔══════════════════════════════════════════════╗{RESET}")


# ==========================================
#                 INSTRUCOES
# ==========================================

def instrucoes():

    limpar_tela()
    cabecalho()

    print(f"\n{AMARELO}              COMO JOGAR{RESET}\n")

    print("  1. O computador escolhe um time aleatoriamente.")
    print("  2. Você deve descobrir o nome do time.")
    print("  3. Digite uma letra por tentativa.")
    print("  4. Letras certas revelam o nome do time.")
    print("  5. Letras erradas desenham o boneco.")
    print("  6. Você tem 6 erros antes de perder!")
    print("  7. Também pode tentar adivinhar o nome completo.")

    print(f"\n{VERDE}       BOA SORTE, CAMPEÃO!{RESET}")

    input("\n  Pressione ENTER para voltar...")


# ==========================================
#            MOSTRAR A TELA DO JOGO
# ==========================================

def mostrar_jogo(time_secreto, letras_certas,
                 letras_erradas, erros, pontos):

    limpar_tela()
    cabecalho()

    print(f"\n{AMARELO}       ★ DESAFIO EM ANDAMENTO ★{RESET}")

    # MOSTRAR O BONECO
    print(f"{VERMELHO}{BONECO[erros]}{RESET}")

    # MOSTRAR AS LETRAS DO TIME
    palavra = ""

    for letra in time_secreto:

        if letra == " ":
            palavra += "   "

        elif normalizar(letra) in letras_certas:
            palavra += letra.upper() + " "

        else:
            palavra += "_ "

    print(f"\n{AMARELO}{NEGRITO}  ⚽ ACERTE O TIME:{RESET}")
    print(f"{BRANCO}{NEGRITO}  {palavra}{RESET}")

    # INFORMACOES DO JOGO
    print(f"\n{CIANO}  ═══════════════════════════════════{RESET}")

    print(f"  {VERDE}ACERTOS: {len(letras_certas)}{RESET}")
    print(f"  {VERMELHO}ERROS: {erros}/6{RESET}")
    print(f"  {AMARELO}TENTATIVAS RESTANTES: {6 - erros}{RESET}")
    print(f"  {ROXO}PONTUAÇÃO: {pontos}{RESET}")

    # LETRAS UTILIZADAS
    utilizadas = sorted(letras_certas | letras_erradas)

    print(f"\n  {BRANCO}LETRAS UTILIZADAS:{RESET}")

    if utilizadas:

        for letra in utilizadas:

            if letra in letras_certas:
                print(f"{VERDE}[{letra.upper()}]{RESET}", end=" ")

            else:
                print(f"{VERMELHO}[{letra.upper()}]{RESET}", end=" ")

        print()

    else:
        print(f"{CINZA}  Nenhuma letra utilizada.{RESET}")

    # LETRAS ERRADAS
    print(f"\n  {VERMELHO}LETRAS ERRADAS:{RESET}")

    if letras_erradas:

        print("  " + ", ".join(
            letra.upper()
            for letra in sorted(letras_erradas)
        ))

    else:
        print(f"  {CINZA}Nenhuma.{RESET}")

    print(f"\n{CIANO}  ═══════════════════════════════════{RESET}")


# ==========================================
#                MECANICA DO JOGO
# ==========================================

def jogar(pontos):

    time_secreto = random.choice(TIMES)

    letras_certas = set()
    letras_erradas = set()

    erros = 0

    letras_do_time = {
        normalizar(letra)
        for letra in time_secreto
        if letra.isalpha()
    }

    while erros < 6:

        mostrar_jogo(
            time_secreto,
            letras_certas,
            letras_erradas,
            erros,
            pontos
        )

        # VERIFICAR VITORIA
        if letras_do_time.issubset(letras_certas):

            print(f"\n{VERDE}{NEGRITO}")
            print("  ★★★ VOCÊ VENCEU! ★★★")
            print("  PARABÉNS, CAMPEÃO!")
            print(f"{RESET}")

            print(f"  O time era: {AMARELO}{time_secreto.upper()}{RESET}")

            pontos += 100

            print(f"\n  {ROXO}+100 PONTOS!{RESET}")

            return pontos, True

        # RECEBER TENTATIVA
        tentativa = input(
            f"\n{CIANO}  DIGITE UMA LETRA OU O NOME DO TIME: {RESET}"
        ).strip()

        if not tentativa:
            continue

        tentativa_normalizada = normalizar(tentativa)

        # VALIDAR ENTRADA
        if not tentativa_normalizada.replace(" ", "").isalpha():

            print(f"\n{VERMELHO}  Digite somente letras!{RESET}")
            time.sleep(1)
            continue

        # PALPITE DE UMA LETRA
        if len(tentativa_normalizada.replace(" ", "")) == 1:

            letra = tentativa_normalizada

            # VERIFICAR LETRA REPETIDA
            if letra in letras_certas or letra in letras_erradas:

                print(f"\n{AMARELO}  Essa letra já foi utilizada!{RESET}")
                time.sleep(1)
                continue

            # VERIFICAR ACERTO
            if letra in letras_do_time:

                letras_certas.add(letra)

                print(f"\n{VERDE}  ACERTOU! BOA JOGADA!{RESET}")

            else:

                letras_erradas.add(letra)
                erros += 1

                print(f"\n{VERMELHO}  ERROU! O BONECO FOI DESENHADO!{RESET}")

        # PALPITE DO NOME COMPLETO
        else:

            if tentativa_normalizada == normalizar(time_secreto):

                letras_certas.update(letras_do_time)

                continue

            else:

                erros += 1

                print(f"\n{VERMELHO}  NOME INCORRETO! -1 VIDA!{RESET}")

        time.sleep(0.8)

    # ======================================
    #                  DERROTA
    # ======================================

    mostrar_jogo(
        time_secreto,
        letras_certas,
        letras_erradas,
        erros,
        pontos
    )

    print(f"\n{VERMELHO}{NEGRITO}")
    print("  ☠ GAME OVER! VOCÊ FOI ENFORCADO!")
    print(f"{RESET}")

    print(f"  O time era: {AMARELO}{time_secreto.upper()}{RESET}")

    return pontos, False


# ==========================================
#                MENU PRINCIPAL
# ==========================================

def main():

    pontos = 0
    partidas = 0
    vitorias = 0

    while True:

        tela_inicial()

        opcao = input(
            f"\n{CIANO}  ESCOLHA UMA OPÇÃO: {RESET}"
        ).strip()

        # INICIAR JOGO
        if opcao == "1":

            while True:

                pontos, venceu = jogar(pontos)

                partidas += 1

                if venceu:
                    vitorias += 1

                # PLACAR GERAL
                print(f"\n{CIANO}  ═══════════════════════════════════{RESET}")

                print(f"  PARTIDAS JOGADAS: {partidas}")
                print(f"  VITÓRIAS: {vitorias}")
                print(f"  PONTUAÇÃO TOTAL: {pontos}")

                print(f"{CIANO}  ═══════════════════════════════════{RESET}")

                # JOGAR NOVAMENTE
                novamente = input(
                    f"\n{AMARELO}  JOGAR NOVAMENTE? (S/N): {RESET}"
                ).strip().lower()

                if novamente != "s":
                    break

        # MOSTRAR INSTRUCOES
        elif opcao == "2":

            instrucoes()

        # SAIR DO JOGO
        elif opcao == "3":

            limpar_tela()
            cabecalho()

            print(f"\n{AMARELO}  OBRIGADO POR JOGAR FORCA FC!{RESET}")
            print(f"{VERDE}  ATÉ A PRÓXIMA, CAMPEÃO!{RESET}\n")

            break

        # OPCAO INVALIDA
        else:

            print(f"\n{VERMELHO}  OPÇÃO INVÁLIDA!{RESET}")
            time.sleep(1)


# ==========================================
#               EXECUTAR O JOGO
# ==========================================

if __name__ == "__main__":
    main()



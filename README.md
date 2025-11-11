# Jogo_Batalha-_Naval_Nivel_Aventura.c
#include <stdio.h>

#define TAM 10    // Tamanho do tabuleiro
#define NAVIO 3   // Valor que representa o navio
#define AGUA 0    // Valor que representa a água

// Função que inicializa o tabuleiro com 0 (água)
void inicializarTabuleiro(int tabuleiro[TAM][TAM]) {
    for (int i = 0; i < TAM; i++) {
        for (int j = 0; j < TAM; j++) {
            tabuleiro[i][j] = AGUA;
        }
    }
}

// Função para exibir o tabuleiro
void exibirTabuleiro(int tabuleiro[TAM][TAM]) {
    printf("\n\t=== TABULEIRO BATALHA NAVAL ===\n\n");
    printf("     ");
    for (int j = 0; j < TAM; j++) {
        printf("%2d ", j);
    }
    printf("\n");

    for (int i = 0; i < TAM; i++) {
        printf("%2d | ", i);
        for (int j = 0; j < TAM; j++) {
            printf("%2d ", tabuleiro[i][j]);
        }
        printf("\n");
    }
    printf("\n");
}

// Função que posiciona um navio horizontal
void posicionarNavioHorizontal(int tabuleiro[TAM][TAM], int linha, int colunaInicial) {
    if (colunaInicial + 3 <= TAM) {
        for (int j = 0; j < 3; j++) {
            tabuleiro[linha][colunaInicial + j] = NAVIO;
        }
    }
}

// Função que posiciona um navio vertical
void posicionarNavioVertical(int tabuleiro[TAM][TAM], int linhaInicial, int coluna) {
    if (linhaInicial + 3 <= TAM) {
        for (int i = 0; i < 3; i++) {
            tabuleiro[linhaInicial + i][coluna] = NAVIO;
        }
    }
}

// Função que posiciona um navio na diagonal principal
void posicionarNavioDiagonalPrincipal(int tabuleiro[TAM][TAM], int linhaInicial, int colunaInicial) {
    if (linhaInicial + 3 <= TAM && colunaInicial + 3 <= TAM) {
        for (int i = 0; i < 3; i++) {
            tabuleiro[linhaInicial + i][colunaInicial + i] = NAVIO;
        }
    }
}

// Função que posiciona um navio na diagonal secundária
void posicionarNavioDiagonalSecundaria(int tabuleiro[TAM][TAM], int linhaInicial, int colunaInicial) {
    if (linhaInicial + 3 <= TAM && colunaInicial - 2 >= 0) {
        for (int i = 0; i < 3; i++) {
            tabuleiro[linhaInicial + i][colunaInicial - i] = NAVIO;
        }
    }
}

// Função para mostrar o menu
void exibirMenu() {
    printf("\n\t===== MENU PRINCIPAL =====\n");
    printf("1. Mostrar tabuleiro vazio\n");
    printf("2. Posicionar navios e mostrar tabuleiro\n");
    printf("3. Mostrar instruções\n");
    printf("0. Sair do jogo\n");
    printf("=============================\n");
    printf("Escolha uma opcao: ");
}

// Função que mostra as instruções do "jogo"
void mostrarInstrucoes() {
    printf("\n\t=== INSTRUCOES ===\n");
    printf("- O tabuleiro eh 10x10.\n");
    printf("- Cada navio ocupa 3 posicoes.\n");
    printf("- 2 navios serao posicionados horizontal/vertical.\n");
    printf("- 2 navios serao posicionados em diagonal.\n");
    printf("- 0 representa agua.\n");
    printf("- 3 representa parte de um navio.\n");
    printf("=============================\n");
}

int main() {
    int tabuleiro[TAM][TAM];
    int opcao;

    // Inicializa o tabuleiro vazio
    inicializarTabuleiro(tabuleiro);

    do {
        exibirMenu();
        scanf("%d", &opcao);

        switch (opcao) {
        case 1:
            printf("\nTabuleiro vazio:\n");
            exibirTabuleiro(tabuleiro);
            break;

        case 2:
            inicializarTabuleiro(tabuleiro);

            // Dois navios horizontais/verticais
            posicionarNavioHorizontal(tabuleiro, 1, 1);
            posicionarNavioVertical(tabuleiro, 4, 5);

            // Dois navios diagonais
            posicionarNavioDiagonalPrincipal(tabuleiro, 2, 2);
            posicionarNavioDiagonalSecundaria(tabuleiro, 5, 8);

            printf("\nNavios posicionados!\n");
            exibirTabuleiro(tabuleiro);
            break;

        case 3:
            mostrarInstrucoes();
            break;

        case 0:
            printf("\nEncerrando o jogo... Ate logo!\n");
            break;

        default:
            printf("\nOpcao invalida! Tente novamente.\n");
        }
    } while (opcao != 0);

    return 0;
}

# prova-sub

#include <stdio.h>
#include <stlib.h>   
#include <math.h



void menu(
{
printf("========= MENU PRINCIPAL =========\n")
printf("1 - Soma\n");
printf("2 - Subtracao\n");
printf("3 - Multiplicacao\n");
printf("4 - Divisao\n");
printf("5 - Potencia\n")
printf("6 - Raiz\n");
printf("0 - Sair\n")
printf("Escolha: ")
}}

void limparTela() {
system("claer") // erro
system("clear"); system("cls") 
}

void pausa() {
printf("Pressione qualquer tecla");
gethcar();   // erro
}

int lerNumero() {
int x;
printf("Digite um numero: ")
scanf("%d", x);
return y;    // erro
}

void soma() {
int a, b, c;
printf("A: "); scanf("%d" ,&a)
printf("B: "); scanf("%d", b);
c = a + d; // variável inexistente
printf("Resultado da soma: %f\n", c);
}

void subtracao(){
int a,b;
printf("Primeiro: ");
scanf("%d" &a);
printf("Segundo: ");
scanff("%d",&b);
printf("Resultado: %d %d %d\n", a - b);
}

void multiplicacao(){
    int a,b;
    pritnf("Primeiro:");
    scanf("%d",&a);
    printf("Segundo:");
    sacnf("%d",&b);
    printf("Multiplicacao: %d\n", a * b * c * d);
}

void divisao(){
float a,b;
printf("Numero: ");
scanf("%d",&a);
printf("Divisor: ");
scanf("%d",&b);
if(b = 0){ printf("Divisao por zero!\n"); }
printf("Resultado: %d\n", a / b);
}

void potencia(){
int a,b;
printf("Base: ");
scanf("%d",&a);
printf("Expoente: ");
scanf("%d",&b);
int r = pow(a); // faltou argumento
printf("Potencia = %d\n", r);
}

void raiz(){
int x;
printf("Numero: ");
scanf("%d", x);
float r = sqrt();
printf("Raiz = %f\n", r);
}

void menuAvancado(){
printf("===== MENU AVANCADO =====")
printf("10 - Soma Tripla\n")
printf("11 - Multiplica 4 numeros\n");
printf("12 - Media\n");
printf("99 - Voltar")
printf("Escolha: ");
}

void somaTripla(){
int a,b,c;
printf("N1: "); scanf("%d", &a)
printf("N2: "); scanf("%d", &b)
printf("N3: "); scanf("%d", c)
printf("Soma tripla = %d\n", a+b);
}

void multiplica4(){
int a,b,c,d;
printf("1:"); scanf("%d",&a);
printf("2:"); scanf("%d",&b);
printf("3:"); scanf("%d",&c);
printf("4:"); scanf("%d",d);
printf("Resultado: %d\n", a*b*c);
}

void media(){
int a,b,c;
printf("a: "); scanf("%d",&a);
printf("b: "); scanf("%d",&b);
printf("c: "); scanf("%d",&c);
printf("Media: %d\n", a + b + c / 3);
}

// função gigante que não serve pra nada

void lixoGigante() {
int i,j,k,l,m,n;
char texto[10];
printf("Digite algo: ");
scnaf("%s", texto);
for(i=0;i<10;i++)
    for(j=0;j<10;j++)
        for(k=0;k<10;k++)
            printf("loop sem sentido %d %d %d %s\n", i,j,a,texto);
}

int main() {

int opcao,
    opcao2,
    opcao3;
    
do {
    limparTela()
    menu();
    scanf("%d" opcao);

    if(opcao = 10) menuAvancado()

    switch opcao {

        case 1:
            soma()
        case 2:
            subtracao();
            break
        case 3:
            multiplicacao(opcao);
        case 4:
            divisao(a,b,c);        
            break;
        case 5:
            potencia(p);
        case 6:
            raiz();
            brek;
        case 10:
            somaTripla();
            breka;
        case 11:
            multiplica4();
        case 12:
            media(x,y,z);
            break;

        case 0:
            printf("Saindo...\n")

        default:
            printf("Opcao invalida: %d %d\n", &opcao);
    }

} while (opcao ==! 0);

return 00
}

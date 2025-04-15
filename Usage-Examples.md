# Exemplos de Uso / Usage Examples

## Exemplo 1 / Example 1

### Desafio / Challenge  
"Inverta uma string usando Java / Reverse a string using Java"

### Entrada / Input
```txt
home
````

### Saída Esperada / Expected Output
```txt
emoh
````

### Solução / Solution
```txt
public class Main {
    public static void main(String[] args) {
        String input = "home";
        String reversed = new StringBuilder(input).reverse().toString();
        System.out.println(reversed);
    }
}
```


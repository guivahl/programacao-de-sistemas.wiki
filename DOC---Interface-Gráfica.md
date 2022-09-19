# Criando interface gráfica em Java
Para a criação de uma interface gráfica vamos usar a biblioteca `java.swing` que fornece componentes independentes de plataforma.

## Criando um frame
A primeira coisa que devemos fazer é criar um `JFrame` que são containers, correspondem a uma janela, onde colocaremos nossos botões, campos, etc.

1. Criando um frame, inicialmente ele é criado invisível
```java
import javax.swing.JFrame;  
 
public class JFrameExample {  
    public static void main(String s[]) {  
        JFrame frame = new JFrame("JFrame Example");  
    }  
}  
```
No seu construtor, o frame recebe:

- nome da janela
- configurações do gráfico

2. Configurando o frame
```java
import java.awt.FlowLayout;  
import javax.swing.JButton;  
import javax.swing.JFrame;  
import javax.swing.JLabel;  
import javax.swing.JPanel;  
public class JFrameExample {  
    public static void main(String s[]) {  
        JFrame frame = new JFrame("JFrame Example");    
        frame.setSize(200, 300);  // tamamho
        frame.setLocationRelativeTo(null); // posição relativa da janela na tela, se setada como null é colocado no centro
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE); // a aplicação exita (para a execução) ao fechar a janela, o default é apenas fechar a janela
        frame.setVisible(true);  // muda a visibilidad, agora o frame irá para aparecer
    }  
}  
```

3. Adicionando elementos
```java
import java.awt.FlowLayout;  
import javax.swing.JFrame;   
import javax.swing.JPanel; 
 
public class JFrameExample {  
    public static void main(String s[]) {  
        JFrame frame = new JFrame("JFrame Example");  

        // cria um novo elemento, um panel, uma caixa e seta o layout dela
        JPanel panel = new JPanel();  
        panel.setLayout(new FlowLayout());  
  
        // adiciona o panel a janela criada
        frame.add(panel); 
 
        frame.setSize(200, 300);  
        frame.setLocationRelativeTo(null);  
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);  
        frame.setVisible(true);  
    }  
}  
```

## Criando elementos
Os componentes são criados através de classes disponibilizadas pelo `java.swing`, para cada novo elemento que deseja criar deve instanciar um novo objeto da classe desejada e para adicionar esses componentes em tela, eles devem ser atrelados a um componente que já estava adicionado ao frame, a janela.

Então por exemplo, se você quiser criar um botão dentro de uma caixa, para esse botão aparecer em tela, a caixa deve ter sido adicionada ao frame.

Segue uma lista com elementos básicos para você criar. E <a href="https://www.javatpoint.com/java-swing">nesse link</a> você consegue tem acesso a todos componentes documentados.

<table>
  <tr>
    <th>O que é</th>
    <th>Classe</th>
  </tr>
  <tr>
    <td>Caixa/Box/Container</td>
    <td>JPanel</td>
  </tr>
  <tr>
    <td>Botão</td>
    <td>JButton</td>
  </tr>
  <tr>
    <td>Texto</td>
    <td>JLabel</td>
  </tr>
  <tr>
    <td>Text editável</td>
    <td>JTextField</td>
  </tr>
  <tr>
    <td>Tabela de dados</td>
    <td>JTabel</td>
  </tr>
  <tr>
    <td>Lista de dados</td>
    <td>JList</td>
  </tr>
  <tr>
    <td>Botão radio</td>
    <td>JRadioButton</td>
  </tr>
</table>

### Configurando elementos

As cores são importadas da biblioteca `java.awt`
```java
import java.awt.Color;
```

E devem ser setadas usando os valores desse ENUM Colors
```java
compoent.setBackground(Color.BLACK);
compoent.setForeground(Color.RED);
```

### Exemplo

Criando um botão

```java
import javax.swing.*; 
import java.awt.Color;  

public class ButtonExample {  
public static void main(String[] args) {  
    JFrame f=new JFrame("Button Example");  

    JButton bnt=new JButton("Click Here");  
    bnt.setBounds(50,100,95,30);
    bnt.setBackground(Color.BLACK);
    bnt.setForeground(Color.GRAY);
    bnt.setOpaque(true);
    bnt.setText("Click Here");

    f.add(bnt);  
    f.setSize(400,400);  
    f.setLayout(null);  
    f.setVisible(true);   
}  
}  
```
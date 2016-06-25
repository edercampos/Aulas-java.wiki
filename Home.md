
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package aula17062016;

import java.util.Scanner;

/**
 *
 * @author aluno
 */
public class AgendaJavaVetor {
    
    public static void main(String[] args){
    
        Scanner leitor = new Scanner(System.in);
        
        int n;
        String[] nomes, telefones;
        String procura;
        System.out.println("Informe a quantidade de contatos: ");
        n = leitor.nextInt();
        
        nomes = new String[n];
        telefones = new String[n];
        
        for (int i = 0; i < n; i++) {
            
            System.out.println("Digite o nome: ");
            nomes[i] = leitor.next();
            
            System.out.println("numero de " + nomes[i] + ":");
            telefones[i] = leitor.next();
            
        }
        System.out.println("Digite o nome procurado: ");
        procura = leitor.next();
        
        int i;
        for ( i = 0; i < n; i++) {
            
            if(procura.equals(nomes[i]) ){
            
                System.out.println("nome: " + nomes[i]);
                System.out.println("fone" + telefones[i]);
                break;
            
            }
            
        }
        if( i == n){
            
                System.out.println("Contato não encontrado ");
            
        }
        
    }
    
}

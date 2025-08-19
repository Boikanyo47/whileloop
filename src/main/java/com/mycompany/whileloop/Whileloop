/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.whileloop;
import javax.swing.JOptionPane;

/**
 *
 * @author RC_Student_lab
 */
public class Whileloop {

    public static void main(String[] args) {
        //program state changed by user during run time
        int state = 0;
        int counter = 0;
        while(state == 0 ){//begin loop
            JOptionPane.showMessageDialog(null,"loop number:" + counter);
            counter++;
            
            //local integer variable 
            int choice = Integer.parseInt(JOptionPane.showInputDialog("Do want to continue?\n 1 No, 0+Yes"));//prompt user
            state= choice;
            
            switch(choice){
                case 0:
                    break;
                case 1:
                    JOptionPane.showConfirmDialog(null, "User terminated the program");
                    break;
                default:
                    JOptionPane.showConfirmDialog(null,"Wrong input");
                            
                        
            }//end of switch
        }//end of while loop  
    }//end of main
}// end of class

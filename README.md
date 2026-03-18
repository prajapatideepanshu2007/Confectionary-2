# Confectionary-2
My second c program after updating myself

#include <stdio.h>
int main() 
{
    int choice, number_item;
    float total = 0;

    printf("==== 🫠Welcome to My Sweet Shop🤤 ====\n");

    while(1)
    {
        printf("\nMenu:\n");
        printf("1. Chocolate - 10₹\n");
        printf("2. Candy     -  5₹\n");
        printf("3. Cake      - 50₹\n");
        printf("4. Rasgulla  - 10₹\n");
        printf("5. Samosa    - 15₹\n");
        printf("6. Jalebi    - 10₹\n");
        printf("7. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);


        if(choice == 7)
        {
            break;
        }
        
        if(choice != 1 && choice != 2 &&
           choice != 3 && choice != 4 &&
           choice != 5 && choice != 6)
        {
            printf("Invalid choice!\n");
            break;
        }
        
        
        printf("Enter quantity: ");
        scanf("%d", &number_item);

        if(choice == 1)
        {
            total = total + (10 * number_item);
        }
        else if(choice == 2)
        {
            total = total + (5 * number_item);
        }
        else if(choice == 3)
        {
            total = total + (50 * number_item);
        }
        if(choice == 4)
        {
            total = total + (10 * number_item);
        }
        else if(choice == 5)
        {
            total = total + (15 * number_item);
        }
        else if(choice == 6)
        {
            total = total + (10 * number_item);
        }
    }

    printf("\nTotal Bill = %.2f₹\n", total);
    printf("Thank you for visiting!❣️❣️❣️❣️❣️\nPlease Visit Again😃😃🤠😃😃");

    return 0;
}

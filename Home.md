package ders15_onerLoading_whileLoop;

import java.util.Scanner;

public class C04_WhileLoop {
    public static void main(String[] args) {

        /*
        Kullanicinin toplanmak uzere tamsayilar alin
        kullanici 0'dan basarsa sayi alma islemini bitirin

        kullanicinin kac sayi girdigini ve bu sayilarin toplaminin kac oldugunu yazdirin
         */


        Scanner scan= new Scanner(System.in);
        int girilenSayi=0;

        int sayac=0;
        int toplam=0;

        while (girilenSayi !=0) {
            System.out.println("Lutfen toplmaka icin tamsayi girin" +
                    "\nBitirmek icin 0!a basin");

            girilenSayi = scan.nextInt();
            if (girilenSayi != 0) {
                sayac++;
                toplam = toplam + girilenSayi;
            }
        }


            System.out.println("Girilen" + sayac + "adet sayinin toplami :"+toplam);


    }
}


# emu8086-Arra


.model small
.stack 100h 

.data
arr db 2,5,0,7,3,8,9
chArr db 'C','X','A','Q','W'

 
.code 

main proc 
    
      mov ax,@data
      mov ds,ax
                   
                   
                   
 lea si, arr
 mov dl, si[0]
 add dl, 48
 mov ah,2
 int 21h 
 
 
 
  lea si, arr
 mov dl, si[1]
 add dl, 48
 mov ah,2
 int 21h   
 
 
  lea si, arr
 mov dl, si[2]
 add dl, 48
 mov ah,2
 int 21h
 
 
        
        
     
    
    main endp
end main

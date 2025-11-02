**# Formulário de consultoria em phyton**

# Janela principal
janela = tk.Tk()
janela.title("Minha Janela")
janela.geometry('600x400')
janela.configure(bg=co2)

# Frame superior
frame_cima = Frame(janela, width=600, height=70, bg=co2)
frame_cima.pack(side='top', fill='x')

# Label dentro do frame_cima
app_nome = Label(frame_cima, text='Formulario de Consultoria', anchor=NW,
                 font=('Ivy', 13, 'bold'), bg=co2, relief='flat', fg=co4)
app_nome.place(x=10, y=10)

# Frame inferior (configurado para conter o formulário)
frame_baixo = Frame(janela, width=600, height=330, bg=co1)
frame_baixo.pack(side='top', fill='both', expand=True)

# Campo "Nome" dentro do frame_baixo
I_nome = Label(frame_baixo, text='Nome', anchor=NW, font=('Ivy', 10, 'bold'),
               bg=co1, fg=co4, relief='flat')
I_nome.place(x=10, y=10)

# Exemplo de entrada para o nome
entry_nome = tk.Entry(frame_baixo, font=('Ivy', 10))
entry_nome.place(x=70, y=10, width=200, height=24)

# Loop da interface
janela.mainloop()
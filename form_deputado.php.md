<?php 
    session_start();
    //$_SESSION['mensagem']="";
    $r = "";
    $x = @$_GET['digito'];
    $r = $x;
    @$_SESSION['tela'] = $_SESSION['tela'] . $r;
   // echo $_SESSION['tela'];
   if((@$_GET['voto'] == 1133) || (@$_GET['voto'] == 5555) || (@$_GET['voto'] == 1570)){
    if(@$_GET['confirmar'] == 'confirmar'){
        //confirmar
        //gravar o voto;
        $votos = @$_GET['voto'];
        $arquivo = "votos.txt";
        $conteudo = "$votos,";
        $abertura = fopen($arquivo,"a");
        
        $gravacao = fwrite($abertura, $conteudo);
        fseek($abertura, 0);
        $leitura = fread($abertura, filesize($arquivo));
        fclose($abertura);
        unset($_SESSION['tela']);  
        echo "Voto Confirmado";
    }
    }else if(((@$_GET['voto'] == '') || (@$_GET['branco'] == 'branco') ) && (@$_GET['confirmar'] == 'confirmar')){
        //branco
		//gravar o voto em branco;
		$votos = @$_GET['voto'];
        $arquivo = "votosnulos.txt";
        $conteudo = "$votos,";
        $abertura = fopen($arquivo,"a");
        
        $gravacao = fwrite($abertura, $conteudo);
        fseek($abertura, 0);
        $leitura = fread($abertura, filesize($arquivo));
        fclose($abertura);
        unset($_SESSION['tela']);
         echo "Voto Branco";
        
    }else if(@$_GET['corrigir'] == 'corrigir'){
        //limpar
        unset($_SESSION['tela']);
    }else if((@$_GET['voto'] != 1133) || (@$_GET['voto'] != 5555) || (@$_GET['voto'] != 1570)){
        if(@$_GET['confirmar'] == 'confirmar'){
        //limpar
        // gravar o voto nulo
		$votos = @$_GET['voto'];
        $arquivo = "votosnulos.txt";
        $conteudo = "$votos,";
        $abertura = fopen($arquivo,"a");
        
        $gravacao = fwrite($abertura, $conteudo);
        fseek($abertura, 0);
        $leitura = fread($abertura, filesize($arquivo));
        fclose($abertura);
        unset($_SESSION['tela']);
         echo "Voto Nulo";
        }
    }
?>
<html>
    <head>
        <meta charset="UTF-8">
		<link rel="stylesheet" type="text/css" href="estilo.css">
    </head>
    <body>
        <h1>Deputado</h1>
        <?php echo @$_SESSION['mensagem']; ?>
        <form action="" method="get">
            <div id="numero">
					<label>Número</label>
					<input type="text" value="<?php echo @$_SESSION['tela']; ?>" name="voto" readonly="">
            </div>
            <div id="teclado">
                <input type="submit" name="digito" value="1"/>
				<input type="submit" name="digito" value="2"/>
				<input type="submit" name="digito" value="3"/><br />
				<input type="submit" name="digito" value="4"/>
				<input type="submit" name="digito" value="5"/>
				<input type="submit" name="digito" value="6"/><br />
				<input type="submit" name="digito" value="7"/>
				<input type="submit" name="digito" value="8"/>
				<input type="submit" name="digito" value="9"/><br />
				<input type="submit" name="digito" value="0"/><br />
				<button type="submit" name="branco" value="branco" id="branco">Branco</button>
                <input type="reset" name="corrigir" value="Corrigir" id="corrigir"/>
                <button type="submit" name="confirmar" value="confirmar" id="confirmar">Confirmar</button>
            </div>
			<div id="pro">
				<a href="governador.php">Próximo</a>
			</div>
        </form>
		<div id="tabela">
			<table border="1">
				<tr>
				<th>Candidato</th>
				<th>Número</th>
				</tr>
				<tr>
				<td>Luara</td>
				<td>1133</td>
				</tr>
				<tr>
				<td>Roberto</td>
				<td>5555</td>
				</tr>
				<tr>
				<td>João</td>
				<td>1570</td>
				</tr>
			</table>
		</div>
    </body>
</html>

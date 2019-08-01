# Instalação

## Pré-requisitos
Para executar o notebook, é necessário ter o [Python 3.6](https://www.python.org/downloads/) e [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/) instalados.\
É necessário baixar os dados de baixa frequência (`low_freq.tar.bz2`) do dataset [REDD](http://redd.csail.mit.edu/) e da residência A (`HomeA-electrical.tar.gz`) do dataset [*Smart**](http://traces.cs.umass.edu/index.php/Smart/Smart), além dos arquivos `forecast.ipynb`, `info_vis.ipynb` e `load_house.py` disponíveis neste repositório.

## Criar ambiente virtual
Para facilitar a gerência de dependências entre bibliotecas, crie um ambiente virtual no Conda por meio do comando:\
`conda create --name myenv`

## Instalar dependências
Ative o ambiente virtual com o comando:\
`conda activate myenv`

Instale as bibliotecas necessárias para o projeto:\
`yes y | (conda install matplotlib && conda install numpy && conda install pandas && conda install statsmodels && pip install pmdarima)`

## Abrir o Jupyter Notebook
Ainda no ambiente virtual, execute o seguinte comando:\
`jupyter notebook`

## Executar Notebooks
Para executar os Notebooks `forecast.ipynb` e `info_vis.ipynb` corretamente, o arquivo `load_house.py` deve estar no mesmo diretório.\
Em seguida, adicione os dados do dataset *REDD* (pasta `low_freq`) e *Smart** (pasta `HomeA`) ao diretório base do projeto.
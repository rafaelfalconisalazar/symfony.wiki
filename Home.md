
# Ejemplo de restapi con symfony3.4



## Tecnologías
* `Php symfony`
* `Mysql`
* `PostgreSQL`

## Herramienta
* `PhpStrom`
* `Visual Studio Code`
* `Xampp`

### Lista de Comandos frecuentes
> 1. Symfony ver version 
>      * `>php bin/console --version`
>      * `>php bin/console debug:router`
> 1. Composer
>      * `>composer install `
>      * `>composer update`
>      * `>composer require --dev phpunit/phpunit ^7`
> 1. Server Symfony 
>      * `>php bin/console server:run`

> 1. Doctrine 
>      * `>php bin\console generate:doctrine:entity`
>      * `>php bin\console generate:schema:validate`
>      * `>php bin\console generate:schema:create`
>      * `>php bin\console generate:schema:create  --env=test`
>      * `>php bin\console generate:schema:update --force`
>      * `>php bin\console generate:schema:update --force --env=test `
> 1. Mapeo entidades:
> Many to Many:
> funciones para agregar o eliminar objetos en arreglos:
> public function addPost(Post $post){
>       if(!$this->posts->contains($post)){
>           $this->posts[]=$post;
>       }
>       return $this;
>   }
>   public function removePos(Post $post){
>       if($this->posts->contains($post)){
>           $this->posts->removeElement($post);
>       }
>       return $this;
>   }
> query en dql para buscar entidades que tengan en su arreglo otra:
>public function findPostByTag($name)
> {
>       $query = $this->createQueryBuilder('post')
>           ->innerJoin('post.tags', 'tags', 'WITH', 'tags.name = :name')
>           ->setParameter('name', $name);
>
>      return $query
>      ->getQuery()
>      ->getResult();
>   }

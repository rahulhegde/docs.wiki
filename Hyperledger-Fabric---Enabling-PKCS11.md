developer@rahul-Inspiron-7573:~/workspace/go-ws/src/github.com/hyperledger/fabric$ git diff Makefile docker-env.mk
diff --git a/Makefile b/Makefile
> index 4e2ed8e9b..ffbd3f0c7 100755
> --- a/Makefile
> +++ b/Makefile
> @@ -79,7 +79,7 @@ METADATA_VAR += BaseDockerNamespace=$(BASE_DOCKER_NS)
>  
>  GO_LDFLAGS = $(patsubst %,-X $(PKGNAME)/common/metadata.%,$(METADATA_VAR))
>  
> -GO_TAGS ?=
> +GO_TAGS ?= pkcs11
>  
>  CHAINTOOL_URL ?= https://nexus.hyperledger.org/content/repositories/releases/org/hyperledger/fabric/hyperledger-fabric/chaintool-$(CHAINTOOL_RELEASE)/hyperledger-fabric-chaintool-$(CHAINTOOL_RELEASE).jar
 
diff --git a/docker-env.mk b/docker-env.mk
> index 1c5236fb7..e73e21979 100644
> --- a/docker-env.mk
> +++ b/docker-env.mk
> @@ -66,7 +66,7 @@ DOCKER_DYNAMIC_LINK ?= false
>  DOCKER_GO_LDFLAGS += $(GO_LDFLAGS)
>  
>  ifeq ($(DOCKER_DYNAMIC_LINK),false)
> -DOCKER_GO_LDFLAGS += -linkmode external -extldflags '-static -lpthread'
> +DOCKER_GO_LDFLAGS += -linkmode external -extldflags '-lpthread'
>  endif
 

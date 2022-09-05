# Version:2021-11-25
# Makefile LaTeX-PDF

PROJECT:=DiscreteMathematics

BUILD_DIR:=build

OUTPUT:=${BUILD_DIR}/${PROJECT}.pdf

FLAGS:=-xelatex -synctex=1 -interaction=nonstopmode -file-line-error -output-directory=${BUILD_DIR}

TEXS:=\
	lib/LaTeXHead.tex \
	lib/ExtensionTable.tex\
	lib/ExtensionFigure.tex\
	lib/ExtensionMathSymb.tex\
	lib/ExtensionMathEnv.tex\
	local/LocalPackage.tex \
	local/LocalCommand.tex	${PROJECT}.tex \
	Chapter01.tex

default: ${BUILD_DIR} ${OUTPUT}
	@echo Makefile: Done!

${OUTPUT}: ${TEXS}
	latexmk ${FLAGS} ${PROJECT}.tex 

${BUILD_DIR}:
	mkdir -p ${BUILD_DIR}

run:default
	start ${OUTPUT}

clean:
	rm ${BUILD_DIR}/${PROJECT}.*

output:
	@echo ${OUTPUT}
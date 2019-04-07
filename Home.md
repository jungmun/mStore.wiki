1. 코드설명
1) Product View에서 아래 항목 추가(products.jsp)

<td> <a href="<c:url value="/viewProduct/${product.id}" />"> 
<i class="fa fa-info-circle"></i> </a> </td>

 ---> 각각의 product 정보 확인을 위해 우측에 i표시 아이콘을 클릭하면 /viewProduct/${product.id} 의 request가 발생한다.

2) ProductController.java에서 아래 항목 추가

        @RequestMapping("/viewProduct/{productId}")
	public String viewProduct(@PathVariable int productId, Model model) {

		Product product = productService.getProductById(productId);
		model.addAttribute("product", product);
		
                return "viewProduct";
         }

 ---> /viewProduct/${product.id} 의 request를 처리하는 viewProduct 메서드를 ProductController에 추가 작성한다.
매개 변수로 넘어온 productId에 해당하는 product객체를 얻어오고,
model에 productId에 해당하는 객체를 추가한 후 viewProduct(logical view name)를 return하여 viewProduct 페이지로 이동한다.

3) Product Detail Page에서는 BootStrap의 Grid 시스템을 사용한다(viewProduct.jsp)

<div class="row">
	  <div class="col-md-6">
		<c:set var="imageFilename" value="/resources/images/${product.id}.jpg" />
		<img src="<c:url value="${imageFilename}" />" alt="image" style="width: 80%" />
				
		<div class="col-md-6">
		   <h3>${product.name}</h3>
		   <p>${product.discription}</p>
		   <p>Manufacturer : ${product.manufacturer}</p>
		   <p>Category : ${product.category}</p>
		   <p>${product.price} 원</p>
	        </div>
	</div>
</div>

--->ProductController에서 model에 추가한 product의 field를 출력한다.

4) tiles.xml에 추가

  <definition name="viewProduct" extends="base">
    <put-attribute name="title" value="Product Detail Page" />
    <put-attribute name="body" value="/WEB-INF/views/viewProduct.jsp" />
  </definition>


2. 실행화면

product1 상세보기
![product1 상세보기](https://github.com/jungmun/mStore/blob/master/src/main/webapp/resources/images/result1.JPG)

product2 상세보기
![product2 상세보기](https://github.com/jungmun/mStore/blob/master/src/main/webapp/resources/images/result2.JPG)

product3 상세보기
![product3 상세보기](https://github.com/jungmun/mStore/blob/master/src/main/webapp/resources/images/result3.JPG)
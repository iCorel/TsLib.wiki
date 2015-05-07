`		<div class="input-group" data-ctrl="select" data-url="/search/product">
			@Html.HiddenFor(x => x.ProductId)
			<input name="ProductName" value="@(Model.Product==null?"":Model.Product.UName)" class="form-control" autocomplete="off" />
			<div class="input-group-btn">
				<i class="icon-ban-circle"></i>
			</div>
			<ul></ul>
		</div>`
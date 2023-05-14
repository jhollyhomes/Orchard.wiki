This liquid example includes 
* Loading content items
* Sorting content items
* IF statements, Assignments, Addition

 ``` 
{% assign sponsorsList = Content["alias:sponsors"] %}
{% assign sponsors = sponsorsList | list_items %}
{% assign sortedsponsors = sponsors | sort:"Content.ContainedPart.Order" %}

{% assign my_num = 1 %}

  {% for item in sortedsponsors %}
    {% if my_num == 1 %}
        <div class="carousel-item active">
            <div class="col-md-3">
                <div class="card card-body">
                    <img class="img-fluid" src="https://via.placeholder.com/640x360?text=1">
                </div>
            </div>
        </div>
    {% else %}
        <div class="carousel-item">
            <div class="col-md-3">
                <div class="card card-body">
                    <img class="img-fluid" src="{{ "https://via.placeholder.com/640x360?text=" | append: my_num }}">
                </div>
            </div>
        </div>
    {% endif %}

    {% assign my_num = my_num | plus: 1 %}

    {{ my_num }}

  {% endfor %}
 ``` 